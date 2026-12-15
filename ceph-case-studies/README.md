
# Ceph – Case Studies

## 1. OSD and CRUSH

### Case 1.1 – Tạo OSD từ các ổ đĩa trên Ceph Node

**Vấn đề:**

Cần sử dụng các ổ đĩa bổ sung trên Ceph Node để tạo OSD và cung cấp dung lượng lưu trữ cho Cluster.

**Cơ chế:**

OSD là thành phần trực tiếp lưu trữ dữ liệu, đồng thời tham gia vào quá trình replication, recovery và phân phối dữ liệu.

**Hướng xử lý:**

1. Kiểm tra các ổ đĩa trên từng node.
2. Xác định chính xác thiết bị chưa được sử dụng.
3. Kiểm tra thiết bị có đủ điều kiện tạo OSD.
4. Sử dụng Cephadm để tạo OSD.
5. Kiểm tra trạng thái OSD sau khi tạo.

**Lệnh kiểm tra:**

```bash
lsblk
ceph orch device ls
ceph orch ps --daemon_type osd
ceph osd tree
ceph osd status
```

**Tạo OSD tham khảo:**

```bash
ceph orch daemon add osd <HOST>:/dev/sdb
```

**Kết quả lab:**

Đã tạo tổng cộng 9 OSD trên 3 Ceph Node, mỗi node có 3 OSD.

**Kết luận:**

Khi tạo OSD cần xác định chính xác ổ đĩa để tránh thao tác nhầm vào ổ hệ điều hành hoặc ổ đang chứa dữ liệu.

---

### Case 1.2 – Cấu hình CRUSH Rule và Replication

**Vấn đề:**

Cần đảm bảo dữ liệu được phân phối trên nhiều Ceph Node để hạn chế mất khả năng truy cập dữ liệu khi một node gặp sự cố.

**Cơ chế:**

CRUSH Rule quyết định cách Ceph lựa chọn OSD để lưu trữ dữ liệu.

Các khái niệm cần quan tâm:

- Failure Domain: Phạm vi lỗi mà Ceph sử dụng để phân phối dữ liệu.
- Host Failure Domain: Phân phối các bản sao trên những Host khác nhau.
- Size: Số lượng bản sao dữ liệu.
- Min_size: Số bản sao tối thiểu để Pool tiếp tục xử lý I/O.

**Ví dụ cấu hình:**

```bash
ceph osd pool create lab-pool 32

ceph osd pool set lab-pool size 3
ceph osd pool set lab-pool min_size 2

ceph osd pool application enable lab-pool rbd
```

**Kiểm tra CRUSH Rule:**

```bash
ceph osd crush rule ls
ceph osd crush rule dump
ceph osd tree
```

**Kết quả lab:**

- Đã tạo Pool `lab-pool`.
- Cấu hình `size=3`, `min_size=2`.
- Sử dụng CRUSH Rule với Host Failure Domain.

**Kết luận:**

Replication giúp tăng khả năng chịu lỗi của dữ liệu. Sử dụng Host Failure Domain giúp các bản sao được phân phối trên nhiều node, hạn chế rủi ro khi một node gặp sự cố.

---

### Case 1.3 – Phân loại HDD và SSD bằng Device Class

**Vấn đề:**

Cần phân loại các OSD thành HDD và SSD để tạo các Pool hoặc Storage Tier tương ứng.

**Cơ chế:**

Ceph hỗ trợ Device Class để phân loại OSD theo loại thiết bị lưu trữ.

Một số Device Class thường gặp:

- `hdd`
- `ssd`
- `nvme`

CRUSH Rule có thể sử dụng Device Class để giới hạn OSD được lựa chọn khi phân phối dữ liệu.

**Lệnh kiểm tra:**

```bash
ceph osd tree
ceph osd crush tree
ceph osd crush class ls
```

Kiểm tra Device Class của OSD:

```bash
ceph osd crush get-device-class <OSD_ID>
```

**Ví dụ thay đổi Device Class:**

```bash
ceph osd crush set-device-class ssd osd.0
```

**Lưu ý:**

Device Class là thông tin phân loại trong CRUSH, không làm thay đổi đặc tính vật lý của ổ đĩa.

Ví dụ: Gán Device Class `ssd` cho một ổ HDD chỉ khiến Ceph phân loại OSD đó vào nhóm SSD. Hiệu năng thực tế vẫn là HDD.

**Kết luận:**

Device Class kết hợp với CRUSH Rule giúp phân chia dữ liệu theo nhóm thiết bị. Không nên sử dụng nhãn SSD giả cho HDD trong môi trường Production vì có thể khiến hệ thống lựa chọn sai Storage Tier.

---

### Case 1.4 – Phân chia OSD cho VM và dành OSD riêng cho Backup

**Vấn đề:**

Cần phân chia 9 OSD thành hai nhóm:
- 6 OSD dành cho dữ liệu VM.
- 3 OSD dành cho mục đích Backup.

**Cơ chế:**

CRUSH Rule có thể giới hạn phạm vi OSD được sử dụng cho một Pool.

Có thể phân chia OSD thành các nhóm riêng và tạo CRUSH Rule tương ứng.

**Hướng xử lý:**

1. Xác định chính xác 6 OSD dành cho dữ liệu VM.
2. Xác định 3 OSD dành cho nhóm Backup.
3. Phân loại OSD theo Device Class hoặc tổ chức CRUSH hierarchy phù hợp.
4. Tạo CRUSH Rule chỉ lựa chọn nhóm OSD dành cho VM.
5. Tạo Pool sử dụng CRUSH Rule đó.
6. Kiểm tra vị trí dữ liệu thực tế sau khi ghi dữ liệu.

**Lệnh kiểm tra:**

```bash
ceph osd tree
ceph osd crush tree
ceph osd pool get <POOL_NAME> crush_rule
ceph osd map <POOL_NAME> <OBJECT_NAME>
```

**Lưu ý:**

Chỉ tạo hai nhóm OSD chưa đủ để đảm bảo dữ liệu được phân chia đúng. Pool phải sử dụng CRUSH Rule tương ứng.

Cần tính toán số lượng bản sao và Failure Domain. Nếu 6 OSD chỉ nằm trên 2 node, không thể mặc định cấu hình `size=3` với Host Failure Domain mà vẫn đảm bảo ba bản sao trên ba host khác nhau.

Ba OSD dành cho Backup cũng không tự động tạo thành bản sao lưu. Cần có cơ chế Backup riêng để lưu và khôi phục dữ liệu.

**Kết luận:**

Có thể kiểm soát OSD được sử dụng cho từng Pool bằng CRUSH Rule. Tuy nhiên, cần thiết kế Failure Domain và Replication phù hợp trước khi triển khai.

---

## 2. RBD – Block Storage

### Case 2.1 – Tạo RBD Image và kiểm tra phân phối dữ liệu

**Vấn đề:**

Cần tạo một Block Device trên Ceph để kiểm tra khả năng lưu trữ và phân phối dữ liệu qua các OSD.

**Cơ chế:**

RBD (RADOS Block Device) cung cấp Block Storage trên Ceph. Dữ liệu được lưu dưới dạng Object trong RADOS Pool và được phân phối đến các OSD thông qua CRUSH.

**Hướng xử lý:**

1. Tạo Pool có application `rbd`.
2. Khởi tạo Pool cho RBD.
3. Tạo RBD Image.
4. Ghi dữ liệu vào Image.
5. Kiểm tra Object và OSD đang lưu trữ dữ liệu.

**Lệnh thực hiện:**

```bash
ceph osd pool application enable lab-pool rbd

rbd pool init lab-pool

rbd create lab-pool/vm-disk-01 --size 10G
```

Kiểm tra Image:

```bash
rbd ls lab-pool
rbd info lab-pool/vm-disk-01
```

Kiểm tra Object và OSD:

```bash
rados -p lab-pool ls
ceph osd map lab-pool <OBJECT_NAME>
```

**Kết luận:**

RBD cho phép sử dụng Ceph như một hệ thống Block Storage. CRUSH quyết định dữ liệu được phân phối đến những OSD nào.

---

### Case 2.2 – RBD Map thất bại do Keyring và Authentication

**Vấn đề:**

Khi thực hiện RBD Map để đưa RBD Image thành thiết bị Block trên máy Linux, thao tác gặp lỗi liên quan đến Keyring.

Các lỗi từng gặp:
- Container Map gặp lỗi Kernel Keyring.
- Host Map gặp lỗi `Malformed input` với Keyring của `client.admin`.

**Nguyên nhân cần kiểm tra:**

- Keyring không đúng định dạng.
- CephX User hoặc Key không hợp lệ.
- Thiếu quyền truy cập Pool.
- Cấu hình Ceph Client không chính xác.
- Kernel hoặc môi trường thực thi không hỗ trợ phương thức Map đang sử dụng.

**Hướng xử lý:**

1. Kiểm tra Ceph Cluster.
2. Kiểm tra CephX User.
3. Kiểm tra nội dung và quyền đọc Keyring.
4. Kiểm tra quyền truy cập Pool.
5. Kiểm tra cấu hình Ceph Client.
6. Kiểm tra phương thức Map phù hợp với môi trường.

**Lệnh kiểm tra:**

```bash
ceph -s
ceph auth ls
ceph auth get client.admin

rbd ls lab-pool
rbd info lab-pool/vm-disk-01
```

**Lệnh Map tham khảo:**

```bash
rbd map lab-pool/vm-disk-01 \
  --id <CLIENT_NAME> \
  --keyring <KEYRING_PATH>
```

**Lưu ý:**

Không nên sử dụng `client.admin` cho ứng dụng hoặc máy Client thông thường. Nên tạo CephX User riêng với quyền tối thiểu cần thiết.

**Kết luận:**

RBD Map cần xác thực thành công với Ceph Cluster. Lỗi Keyring có thể khiến Client không thể truy cập RBD Image dù Cluster vẫn ở trạng thái HEALTH_OK.

---

## 3. Ceph Integration with OpenStack

### Case 3.1 – Tích hợp Ceph RBD với Cinder

**Vấn đề:**

Cần sử dụng Ceph RBD làm Backend cho Cinder để lưu trữ Volume của máy ảo thay vì sử dụng Local LVM.

**Cơ chế:**

Cinder sử dụng Ceph RBD thông qua librados và librbd để quản lý Block Storage.

Luồng hoạt động:

1. Người dùng yêu cầu tạo Volume trên OpenStack.
2. Cinder Scheduler lựa chọn Backend phù hợp.
3. Cinder Volume Service giao tiếp với Ceph.
4. Ceph tạo RBD Image trong Pool.
5. Volume được cung cấp cho VM thông qua cơ chế kết nối Block Storage.

**Hướng xử lý:**

1. Tạo Pool `cinder-volumes`.
2. Khởi tạo Pool cho RBD.
3. Tạo CephX User `client.cinder`.
4. Cấp quyền truy cập Pool.
5. Cấu hình Ceph Client trên Cinder Node.
6. Cấu hình Backend trong `cinder.conf`.
7. Khởi động lại dịch vụ liên quan.
8. Kiểm tra khả năng tạo Volume.

**Lệnh kiểm tra:**

```bash
ceph osd pool ls
ceph osd pool application get cinder-volumes
ceph auth get client.cinder

openstack volume service list
openstack volume backend pool list
```

**Trạng thái lab:**

- Đã tạo Pool `cinder-volumes`.
- Đã bật application `rbd`.
- Đã khởi tạo Pool cho RBD.
- Đã tạo CephX User `client.cinder` với quyền truy cập Pool.

**Kết luận:**

Ceph RBD có thể cung cấp Block Storage cho Cinder. Việc tích hợp cần đảm bảo cấu hình Backend, CephX và kết nối giữa OpenStack với Ceph Cluster.

---

### Case 3.2 – Glance không kết nối được Ceph RBD

**Vấn đề:**

Khi cấu hình Glance sử dụng Ceph RBD làm Image Backend, Glance API gặp lỗi kết nối Ceph.

Một số lỗi từng gặp:

```text
Failed to configure store correctly
RADOS I/O error
Error connecting to the cluster
RADOS permission denied
```

**Nguyên nhân cần kiểm tra:**

- Glance không đọc được Ceph Configuration.
- CephX User hoặc Keyring chưa đúng.
- User chưa có quyền truy cập Pool.
- Sai tên Pool hoặc Backend.
- Network giữa Glance và Ceph không thông.
- Cấu hình `glance-api.conf` chưa chính xác.

**Hướng xử lý:**

1. Kiểm tra trạng thái Ceph Cluster.
2. Kiểm tra Pool dành cho Glance.
3. Kiểm tra CephX User và quyền truy cập.
4. Kiểm tra Keyring trên Glance Node.
5. Kiểm tra cấu hình Backend trong `glance-api.conf`.
6. Kiểm tra Log Glance API.

**Lệnh kiểm tra:**

```bash
ceph -s
ceph osd pool ls
ceph auth ls
```

Kiểm tra cấu hình:

```bash
grep -E 'enabled_backends|default_backend|rbd_store' \
  /etc/glance/glance-api.conf
```

Kiểm tra Log:

```bash
tail -f /var/log/glance/glance-api.log
```

**Kết quả troubleshooting:**

Trong quá trình lab đã ghi nhận hai nhóm lỗi chính:
- Lỗi kết nối RADOS.
- Lỗi RADOS Permission Denied.

Điều này cho thấy cần kiểm tra riêng khả năng kết nối Cluster và quyền truy cập của CephX User.

**Kết luận:**

Glance sử dụng Ceph RBD làm Backend cần có cấu hình kết nối và quyền CephX phù hợp. Lỗi kết nối và lỗi phân quyền cần được phân tích riêng, không nên xử lý như cùng một nguyên nhân.

---

## 4. Monitoring and Troubleshooting

### Case 4.1 – Kiểm tra trạng thái HEALTH của Ceph Cluster

**Vấn đề:**

Cần kiểm tra tình trạng hoạt động của Ceph Cluster và xác định các thành phần đang gặp sự cố.

**Cơ chế:**

Ceph cung cấp cơ chế Health Check để đánh giá trạng thái tổng thể của Cluster.

Một số trạng thái:
- `HEALTH_OK`: Cluster hoạt động bình thường.
- `HEALTH_WARN`: Cluster có cảnh báo cần kiểm tra.
- `HEALTH_ERR`: Cluster có lỗi nghiêm trọng cần xử lý.

**Lệnh kiểm tra:**

```bash
ceph -s
ceph health detail
ceph osd tree
ceph osd status
ceph df
```

**Các thành phần cần kiểm tra:**

| Thành phần | Nội dung |
|---|---|
| MON | Quorum và trạng thái Monitor |
| MGR | Trạng thái Manager |
| OSD | OSD Up/Down và In/Out |
| PG | Trạng thái Placement Group |
| Pool | Dung lượng và cấu hình |
| Capacity | Dung lượng sử dụng và còn trống |

**Kết luận:**

`ceph -s` là lệnh kiểm tra tổng quan quan trọng. Khi xuất hiện cảnh báo cần sử dụng `ceph health detail` để xác định nguyên nhân cụ thể.

---

## 5. References – Tài liệu tham khảo

1. **Ceph Documentation:** https://docs.ceph.com/en/latest/
2. **Cephadm:** https://docs.ceph.com/en/latest/cephadm/
3. **CRUSH Map:** https://docs.ceph.com/en/latest/rados/operations/crush-map/
4. **RBD:** https://docs.ceph.com/en/latest/rbd/
5. **Ceph and OpenStack Integration:** https://docs.ceph.com/en/latest/rbd/rbd-openstack/
6. **OpenStack Cinder:** https://docs.openstack.org/cinder/latest/

**Ghi chú:** Các ví dụ lệnh mang tính tham khảo. Cần đối chiếu với phiên bản Ceph, cấu hình thực tế và quyền của tài khoản trước khi áp dụng trên môi trường Production.
