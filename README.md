# Thuận Nguyễn - Game Product / Game Design

Sinh viên năm 3 Kỹ thuật Phần mềm, UIT. Chú trọng: đặt mục tiêu bằng con số, cho người thật chơi, đọc kết quả rồi quyết định giữ, sửa hay cắt.

**Liên hệ:** NightMareScorn@gmail.com

---

📄 [Teardown: Tower Defense Simulator](https://github.com/NightMareScorn/NightMareScorn/blob/main/teardown.md)

## ⭐ Sightless: game hành động 2D "đánh bằng tai" (Unity, đang làm)
Đồ án môn Thiết kế game - **solo project** - 10/2026 → nay - (https://github.com/NightMareScorn/Sightless)

Một đệ tử chọn cách luyện kiếm pháp bắt buộc phải nhắm mắt và chiến đấu bằng cách **nghe** đòn của địch. Màn hình gần như tối hoàn toàn, người chơi phải nghe âm thanh báo trước để né, đỡ và phản đòn.

**Thể hiện tư duy Product như thế nào:**
- **Luật thiết kế đo được.** Art bible có luật "pixel nào sáng lên phải là thứ nhân vật đã nghe hoặc buộc phải biết", kèm bậc độ sáng cụ thể (100% / ≥70% / 45%) và một phép thử cho mọi tình huống phân vân. → [Art bible](https://github.com/NightMareScorn/Sightless/blob/main/design/art/art-bible.md)
- **Playtest dẫn tới quyết định.** Người chơi thử nhận xét: *"3 kẻ địch ra đòn tuần tự thì dễ đoán quá"*. Tôi thiết kế lại thành **khối 5 lượt**: 2 địch đánh 2 lượt liên tục, địch tiếp theo đánh 1 lượt, thứ tự ngẫu nhiên, không bao giờ 3 lượt liên tục. Sau 4 vòng chơi thử và sửa, nhánh này đạt toàn bộ checklist. → [Checklist combat](https://github.com/NightMareScorn/Sightless/blob/main/docs/testing/dev-07-combat-checklist.md)
- **Chỉnh theo phản hồi, không theo cảm tính.** Ví dụ: âm "blip" của lời thoại được hạ dần từ 50% xuống 30% rồi 20% sau từng lượt nghe thử. Prologue 8 nhịp qua 2 lượt chơi thử; sau lượt 1 có 4 thay đổi thiết kế.
- **Quy trình kiểm thử có cấu trúc.** Có phiếu playtest riêng cho người chơi và người tổ chức (độ vui 1–5, đòn nào khó nghe nhất và vì sao, có bị lạc trong tối không), checklist theo từng tính năng, và mục "điểm lệch so với spec" ghi lại lý do. → [Phiếu playtest](https://github.com/NightMareScorn/Sightless/blob/main/docs/testing/playtest-form.md) - [Checklist Prologue](https://github.com/NightMareScorn/Sightless/blob/main/docs/testing/ld-01-prologue-checklist.md)
- **Dùng AI có kiểm soát.** Làm việc cùng AI coding agent (Claude Code); hơn 900 EditMode test giữ cho logic không vỡ khi thay đổi.

---

## Disaster Haul: game co-op trên Roblox (vai PM + Data)
Môn SE370 - nhóm 7 người - mentor VNG - 10 → 12/2026 - [Chơi trên Roblox](https://www.roblox.com/games/111529665448537/Disaster-Haul)

Game co-op sống sót qua thảm họa và khiêng đồ về base. **Phần của mình:** quản lý dự án (4 MVP cuốn chiếu), tracking plan và module Analytics (Luau, `AnalyticsService`), tổ chức playtest theo nguyên tắc "im lặng quan sát", đọc số liệu trên Creator Dashboard.
- Một quyết định dựa trên số liệu và phân tích: Trong những người chơi không vào màn chơi mà đứng ở lobby thì có hơn 70% là người chơi mới → Có thể là do bị nhầm lẫn ý nghĩa của nút sẵn sàng (vào màn chơi) hoặc do không biết phải làm gì → Quyết định sử dụng câu chữ mô tả rõ ràng hơn và kết hợp sử dụng màu, đồng tăng kích cỡ của nút bấm này lên để người chơi tập trung vào nó hơn.

---

## MarioGame: platformer tự viết engine bằng C++
Môn SE102 - nhóm 4 người - 03 → 07/2026 - [Repo](https://github.com/NightMareScorn/MarioGame)

**Phần của mình:** Phụ trách logic quái (Goomba, Koopa, Bowser), Lucky Block, trạng thái sức mạnh của Mario, các màn 1-1 đến 2-2, HUD, âm thanh, Pause và Game Over.

## EdgeParty: brawler vật lý nhiều người chơi (Unity)
Dự án nhóm 4 người - 2026 - [Repo](https://github.com/AnhGam/EdgeParty)

Kiến trúc server-authoritative, deploy bằng Edgegap. **Phần của mình:** voice chat (Vivox), AudioManager, UI menu chính, 1 phần animation nắm.

---

**Kỹ năng:** Game design (core loop, combat pacing, GDD, art bible) - Playtest và đọc số liệu - Excel/Sheets - Unity/C#, C++, Luau - Git
