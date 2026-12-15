# Bài 4: Vận dụng chuyên sâu - Bảng điều khiển động (Grafana Variables)

## 1. Hướng dẫn tạo biến `instance` loại `Query` trong Grafana

Để tái sử dụng một Dashboard duy nhất cho nhiều server Node Exporter (`app-server-1`, `db-server-1`, `cache-server-1`), thực hiện các bước cấu hình Variable như sau:

1. Mở Dashboard cần cấu hình, nhấn vào biểu tượng **Dashboard settings** (hình bánh răng ở góc trên bên phải).
2. Chọn mục **Variables** ở menu bên trái → nhấn nút **Add variable** (hoặc **New variable**).
3. Tại phần **General**:
   - **Select variable type:** Chọn `Query`.
   - **Name:** `instance` *(tên biến sẽ dùng để gọi trong biểu đồ là `$instance`)*.
   - **Label:** `Server Instance` *(tên hiển thị thân thiện trên menu thả xuống)*.
4. Tại phần **Query options**:
   - **Data source:** Chọn `Prometheus`.
   - **Query type:** `Label values`.
   - **Query:** Nhập hàm truy vấn `label_values(node_uname_info, instance)` (chi tiết ở mục 2).
   - **Refresh:** Chọn `On dashboard load` (tự động cập nhật danh sách server mỗi khi tải trang).
5. Tại phần **Selection options** (tùy chọn nâng cao):
   - **Multi-value:** Bật (`Enabled`) để cho phép chọn xem cùng lúc nhiều server trên một biểu đồ.
   - **Include All option:** Bật (`Enabled`) để thêm tùy chọn `All` giúp theo dõi tổng quan toàn bộ cụm server.
6. Kiểm tra mục **Preview of values** ở cuối trang để đảm bảo danh sách các server hiện ra đầy đủ, sau đó nhấn **Apply** và **Save dashboard**.

![Cấu hình Variable instance](images/01_variable_config.png)

---

## 2. Câu truy vấn PromQL lấy danh sách máy chủ Node Exporter

Câu truy vấn sử dụng trong phần **Query** của Grafana Variable:

```promql
label_values(node_uname_info, instance)