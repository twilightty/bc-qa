---
{"publish":true,"created":"2025-10-14T10:18:15.550+07:00","modified":"2025-10-14T14:19:07.848+07:00","cssclasses":""}
---

[[Công ty đóng tàu Thái Bình Dương/Research phần mềm tương đương/Research phần mềm tương đương]]

Qua tìm hiểu, có thể thấy phần vẽ ở [[Công ty đóng tàu Thái Bình Dương/Vấn đề/Vấn đề]] gần tương đương với triển khai một hệ thống để vẽ dưới dạng tương tự như Whiteboard, sau khi đã triển khai xong, có thể xem xét hỗ trợ lấy dữ liệu qua Grafana để báo cáo.

Một vài project whiteboard trên GitHub điển hình:
- https://github.com/excalidraw/excalidraw
- https://github.com/tldraw/tldraw

>[!info] Cần triển khai thêm phần visualize data:
> Tham khảo qua một số cách sử dụng Grafana để báo cáo data về cho bộ phận quản lý

```md
## 🧩 1. Bản chất vấn đề

- **Excalidraw** là công cụ vẽ diagram (flowchart, architecture diagram, UI wireframe, v.v.), dữ liệu được lưu dưới dạng JSON (vd: `.excalidraw` file).
    
- **Grafana** là nền tảng **visualization từ dữ liệu time-series** (InfluxDB, Prometheus, PostgreSQL, v.v.).  
    → Hai thứ này **không nói chuyện trực tiếp** với nhau.
    

---

## ⚙️ 2. Nếu mục tiêu của bạn là **hiển thị dữ liệu real-time lên sơ đồ Excalidraw**

👉 Cách tiếp cận:

1. **Dùng Excalidraw + Excalidraw Embed API hoặc Excalidraw Plus API.**
    
    - Bạn có thể nhúng Excalidraw vào web app của mình.
        
2. **Kết nối web app đó với Grafana hoặc datasource của Grafana (như Prometheus, InfluxDB, v.v.)**.
    
3. **Inject dữ liệu realtime vào các element trong Excalidraw.**
    
    - Ví dụ: node “Server A” sẽ đổi màu xanh khi metric `up=1` từ Prometheus.
        
    - Cần custom script để update `element.style` của Excalidraw canvas.
        

🧠 Nói cách khác: Grafana → API → Node.js hoặc Python → Excalidraw Embed.

---

## 📡 3. Nếu mục tiêu là **đưa dữ liệu từ Excalidraw (diagram JSON)** sang Grafana để giám sát hoặc phân tích

Ví dụ bạn vẽ sơ đồ hệ thống trong Excalidraw và muốn “biểu đồ hóa” các thành phần trong đó.

✅ Cách làm khả thi:

1. Xuất file `.excalidraw` → JSON.
    
2. Parse JSON để lấy metadata (vd: tên server, IP, trạng thái,... nếu bạn đã ghi trong text box).
    
3. Viết script (Python hoặc Node.js) để push các dữ liệu đó vào:
    
    - **Prometheus exporter** (custom metrics)
        
    - Hoặc **Grafana Loki / InfluxDB / PostgreSQL**
        
4. Grafana đọc datasource đó và hiển thị dashboard tương ứng.
    
```

>[!warning]  Nên tìm hiểu thêm về usecase của công ty đối với phần mềm AVEVA để ứng dụng tốt hơn.
