# 🛡️ Hệ thống Giám sát & Cảnh báo Tấn công Website (Web-IDS)
**Đề tài 519 - PBL4: Hệ điều hành & Mạng máy tính**

## 1. Tổng quan dự án (Project Scope)
Dự án xây dựng một hệ thống giám sát an ninh (IDS) có khả năng tự động theo dõi nhật ký truy cập (access log) từ Web Server trên môi trường Linux. Hệ thống sẽ phân tích các HTTP Request theo thời gian thực để phát hiện sớm các dấu hiệu tấn công (SQL Injection, XSS, Path Traversal) và hiển thị cảnh báo trực quan cho quản trị viên.

## 2. Danh sách chức năng chính (Function List)
* **Log Watcher:** Lắng nghe và bắt sự kiện file `access.log` thay đổi theo thời gian thực.
* **Log Parser & Normalizer:** Trích xuất, giải mã và chuẩn hóa dữ liệu từ chuỗi log thô.
* **Detection Engine:** Đối chiếu dữ liệu truy cập với tập luật (Rules) bảo mật.
* **Web Dashboard:** Hiển thị biểu đồ thống kê và phát cảnh báo (Alert) realtime.

## 3. Sơ đồ luồng hoạt động (Architecture Diagram)

```mermaid
graph TD
    Client[Người dùng / Máy kiểm thử]
    WebServer[Web Server Nginx]
    AccessLog[Nginx Access Log]
    LogWatcher(Log Watcher)
    LogParser(Log Parser)
    Normalizer(Normalizer)
    DetectionEngine{Detection Engine}
    Rules[(Detection Rules)]
    Alert(Create Alert)
    DB[(Database)]
    Dashboard[Web Dashboard]
    Normal[Normal]

    Client -->|HTTP Request| WebServer
    WebServer --> AccessLog
    AccessLog --> LogWatcher
    LogWatcher --> LogParser
    LogParser --> Normalizer
    Normalizer --> DetectionEngine

    Rules -.-> DetectionEngine

    DetectionEngine -->|Normal| Normal
    DetectionEngine -->|Attack| Alert

    Alert --> DB
    DB --> Dashboard