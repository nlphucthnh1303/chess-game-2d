# CHIBI CHESS 2D — AGENT INSTRUCTIONS & RULES

Tài liệu hướng dẫn bắt buộc cho AI Agent khi thao tác trên mã nguồn dự án **Chibi Chess 2D**.

---

## 🎨 QUY TẮC CỐT LÕI: ĐỒ HỌA & HIỆU ỨNG ANIMATION (MANDATORY)

Chi tiết đầy đủ xem tại [.agents/rules/game-graphics-and-animations.md](file:///.agents/rules/game-graphics-and-animations.md).

### 1. Nhân vật & Sprites Chibi
* **Phong cách Chibi cao cấp & Đồng nhất**: Toàn bộ quân cờ Trắng và Đen phải tuân theo phong cách Fantasy Chibi Anime nhất quán. Không pha trộn các phong cách vẽ khác nhau (pixel-art, realistic, 3D phẳng).
* **Định dạng & Alpha Transparency**: Mọi asset quân cờ phải là định dạng **PNG trong suốt (RGBA)** sạch, không có viền thừa (halo/matte fringing).
* **Tỷ lệ hiển thị**: Kích thước quân cờ chiếm khoảng 85% ô cờ (`TILE = 80px`), giữ nguyên tỷ lệ khung hình (`scaleX === scaleY`), tuyệt đối không làm méo hình.
* **Fallback an toàn**: Hàm `createFallbackPiece` luôn sẵn sàng nếu thiếu texture, không được làm crash game.

### 2. Hiệu ứng Animation & Chuyển động
* **Quản lý Tween nghiêm ngặt**:
  * Luôn gọi `this.tweens.killTweensOf(sprite)` trước khi di chuyển, thay đổi tọa độ, hoặc `destroy()` sprite để tránh rò rỉ bộ nhớ (memory leaks) và tween mồ côi (orphaned tweens).
  * Khôi phục hiệu ứng thở (Idle bobbing) mượt mà sau khi quân cờ kết thúc lượt đi.
* **Animation Lock (Chống xung đột trạng thái)**:
  * Trong lúc đang chạy animation (`isAnimating = true`), AI đang tính toán (`aiThinking = true`), hoặc popup đang mở (`promotionPending`), tuyệt đối chặn mọi thao tác click/chọn nước đi mới.
* **Phân lớp hiển thị (Depth Hierarchy)**:
  * Ô cờ & Nước đi gợi ý: `depth 1`
  * Quân cờ đứng yên: `depth 2`
  * Cảnh báo chiếu Vua: `depth 3`
  * **Quân cờ đang bay di chuyển**: `depth 5` (bay đè lên trên tất cả quân khác)
  * Hiệu ứng hạt bụi/nổ bắt quân: `depth 6`
  * Sidebar UI: `depth 10+`
  * Modal phong cấp & Game Over: `depth 100+`
* **Hiệu ứng bắt quân & chiếu tướng**:
  * Bắt quân phải có hiệu ứng va chạm, biến mất dần và hạt bụi (particle impact).
  * Chiếu tướng phải có hiệu ứng hào quang nhấp nháy (pulse glow) báo hiệu nguy hiểm.

### 3. Nguyên tắc Lập trình
* **Tách biệt Logic và View**: Toàn bộ luật cờ vua nằm tại `web/js/chess/ChessLogic.js`, scene hiển thị tại `web/js/scenes/`. Tuyệt đối không đưa mã Phaser vào file logic cờ.
* **Responsive Layout**: Luôn tính toán vị trí qua tọa độ tương đối từ kích thước bàn cờ và lưới (`cellToWorld`, `boardOriginX`, `boardOriginY`).
