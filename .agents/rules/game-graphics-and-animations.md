# GAME GRAPHICS & ANIMATIONS RULES — CHIBI CHESS 2D

Tài liệu quy tắc bắt buộc dành cho AI và lập trình viên khi xử lý đồ họa, nhân vật và hiệu ứng animation trong dự án **Chibi Chess 2D**.
Mọi thay đổi code hoặc tài nguyên đồ họa **BẮT BUỘC** phải tuân thủ nghiêm ngặt các nguyên tắc dưới đây.

---

## 1. TIÊU CHUẨN THIẾT KẾ NHÂN VẬT & SPRITES (CHARACTER & SPRITE STANDARDS)

### 1.1. Phong cách mỹ thuật nhất quán (Chibi Art Style Consistency)
* **Tỷ lệ nhân vật Chibi**: Tỷ lệ đầu - thân chuẩn chibi (khoảng 1:1.8 đến 1:2.2), biểu cảm đáng yêu, đôi mắt to rõ ràng và đường nét mềm mại nhưng dứt khoát.
* **Đồng bộ phong cách (Cohesive Visual Language)**:
  * Toàn bộ 12 quân cờ (6 quân Trắng, 6 quân Đen) phải thuộc cùng một vũ trụ mỹ thuật (Fantasy Chibi Anime).
  * **Phe Trắng (Light Kingdom)**: Tông màu hoàng gia sáng, vàng kim, trắng bạc, ngọc bích, biểu cảm kiên định, anh dũng, tươi sáng.
  * **Phe Đen (Shadow Realm)**: Tông màu bóng đêm tím thẫm, xanh huyền bí, đen mun, đỏ thẫm ma pháp, biểu cảm ngầu, bí ẩn, lém lỉnh.
  * **TUYỆT ĐỐI KHÔNG**: Pha trộn các phong cách đối nghịch nhau (ví dụ: cấm trộn pixel-art với 3D render hoặc vector hoạt hình phẳng).

### 1.2. Độ trong suốt & Chất lượng hình ảnh (Alpha Channel & Clean Cut)
* **Nghiêm cấm viền nền bẩn**: Tất cả sprite quân cờ phải là định dạng **PNG trong suốt (32-bit RGBA)** với kênh alpha sạch 100%. Tuyệt đối không để viền trắng/đen thừa xung quanh mép ảnh (matte fringing/halo effect).
* **Độ phân giải & Tỉ lệ (Aspect Ratio)**:
  * Kích thước ô cờ tiêu chuẩn là `TILE = 80px`. Kích thước hiển thị của quân cờ chiếm khoảng `80% - 90%` chiều cao ô (`~68px - 72px`), chừa khoảng đệm (padding) để không bị tràn chạm mép ô lân cận.
  * **Không méo hình (Preserve Aspect Ratio)**: Khi resize, scale X và scale Y phải luôn bằng nhau (`scaleX === scaleY`). Cấm ép dẹp hoặc kéo giãn làm biến dạng nhân vật.
* **Cơ chế Fallback Graphics chuẩn chỉ**:
  * Nếu một texture quân cờ chưa tải kịp hoặc bị thiếu, hàm `createFallbackPiece` phải vẽ vector canvas/graphics đẹp mắt, có bóng đổ và ký hiệu rõ ràng, tuyệt đối không để xảy ra lỗi crash game hoặc ô trống vô hình.

---

## 2. NGUYÊN TẮC HIỆU ỨNG ANIMATION (ANIMATION & MOTION SYSTEM)

### 2.1. Quản lý vòng đời Tween trong Phaser 3 (Tween Lifecycle & Memory Safety)
* **Tiêu diệt Tween cũ trước khi tác động**: Bất kỳ khi nào một sprite di chuyển, bị ăn hoặc bị tiêu hủy, **BẮT BUỘC** gọi `this.tweens.killTweensOf(sprite)` trước khi thay đổi thuộc tính hoặc gọi `destroy()`.
* **Tránh rò rỉ bộ nhớ (Orphaned Tweens)**: Không bao giờ để lại tween chạy vô tận trên các đối tượng đã bị xóa khỏi scene.
* **Khôi phục Idle Bobbing đúng cách**:
  * Quân cờ đứng yên có chuyển động thở nhẹ (Idle bobbing) để bàn cờ luôn sống động.
  * Khi quân di chuyển, kill idle tween -> chạy tween di chuyển -> khi đến đích (`onComplete`), thiết lập lại idle tween mới tại tọa độ chuẩn của ô mới.

### 2.2. Phân tầng hiển thị (Depth Layering Hierarchy)
Quy định mức chiều sâu (`setDepth`) nghiêm ngặt để tránh hiện tượng đè lấp sai thứ tự:
* `depth = 0`: Nền bàn cờ, hoa văn background.
* `depth = 1`: Các ô cờ (Light/Dark tiles), highlight ô vừa đi (`lastMoveHighlight`), highlight nước đi hợp lệ (`legalMoveDots`).
* `depth = 2`: Quân cờ đứng yên trên bàn cờ.
* `depth = 3`: Cảnh báo chiếu tướng (Check glow / red aura dưới chân Vua).
* `depth = 5`: **Quân cờ đang bay trong animation di chuyển** (đảm bảo bay đè lên trên tất cả quân khác mà không bị che khuất).
* `depth = 6`: Hạt bụi, hiệu ứng va chạm (Dust / Impact particles).
* `depth = 10+`: Sidebar UI, thanh thời gian, thông báo nước đi.
* `depth = 100+`: Modal / Dialog phong cấp (Promotion popup), màn hình Game Over.

### 2.3. Trạng thái khóa hoạt ảnh & Đồng bộ Logic (State Sync & Animation Lock)
* **Khóa thao tác khi đang chạy hoạt ảnh**:
  * Khi `this.isAnimating === true`, `this.promotionPending !== null` hoặc `this.aiThinking === true`: Bàn cờ **KHÔNG ĐƯỢC PHÉP** nhận thêm thao tác click chuột/chọn quân mới để tránh race condition làm sai lệch bàn cờ.
* **Đồng bộ hóa Logic và Render**:
  * Logic bàn cờ (`ChessLogic.js`) là nguồn chân lý duy nhất (Single Source of Truth).
  * Mọi animation chỉ được kích hoạt dựa trên nước đi hợp lệ đã được xác nhận.
  * Sau khi hoàn tất chuỗi animation, đối tượng quản lý sprite `this.pieceSprites[key]` phải phản ánh chính xác vị trí ô cờ mới (`toRow, toCol`).

### 2.4. Tiêu chuẩn nhịp điệu & Cảm giác chuyển động (Game Feel & Easing)
* **Nước đi bình thường**:
  * Thời lượng: `250ms - 350ms` (tùy thuộc thiết lập tốc độ của người chơi).
  * Easing: Dùng `Back.Out` (nhẹ nhàng nảy nhẹ khi đáp) hoặc `Cubic.Out`.
  * Có kèm hiệu ứng hạt bụi nhẹ (`spawnDustParticles`) khi quân đáp xuống ô.
* **Hiệu ứng Bắt quân (Capture FX)**:
  * Quân bắt lao vào -> tạo hiệu ứng va chạm / chớp sáng / rung nhẹ (shake).
  * Quân bị bắt co nhỏ scale (`scale: 0`), mờ dần (`alpha: 0`) trong `150ms - 200ms` kết hợp âm thanh ăn quân sống động trước khi destroy.
* **Chiếu tướng (Check Warning)**:
  * Vua bị chiếu phát hào quang cảnh báo đỏ/tím rung nhịp nhàng (pulsing tween) cho đến khi hết bị chiếu hoặc kết thúc ván.
* **Phong cấp & Nhập thành (Promotion & Castling)**:
  * Nhập thành: Cả Vua và Xe đều phải di chuyển đồng thời hoặc tuần tự mượt mà, không được dịch chuyển tức thời (teleport).
  * Phong cấp: Xuất hiện hiệu ứng biến hình lấp lánh (sparkle transition) khi Tốt biến đổi thành quân cờ mới.

---

## 3. NGUYÊN TẮC KIẾN TRÚC & LẬP TRÌNH (DEVELOPMENT GUARDRAILS)

1. **Tách biệt Logic và Đồ họa**: Không bao giờ nhét mã render, tween, sprite vào trong `ChessLogic.js`. Toàn bộ rendering chỉ nằm trong `web/js/scenes/` và `web/js/utils/`.
2. **Responsive & Không Hardcode Tọa độ**: Mọi tọa độ bàn cờ, quân cờ, khung viền phải tính toán thông qua các hằng số lưới (`TILE`, `boardOriginX`, `boardOriginY`, `cellToWorld`) để đảm bảo không bị lệch khi co giãn màn hình hoặc thay đổi tỷ lệ khung hình.
3. **Độ mượt mà 60 FPS**: Hạn chế tạo mới canvas hoặc nạp texture liên tục trong vòng lặp `update()`. Tất cả texture phải được chuẩn bị trước tại `PreloadScene` hoặc cache trong texture manager.
4. **Kiểm tra trước khi hoàn tất**: Bất kỳ tính năng đồ họa hoặc hiệu ứng mới nào được thêm vào phải đảm bảo không gây lỗi Console (không gọi hàm trên null sprite, không rò rỉ listener, không làm treo game loop).
