# Teardown: Tower Defense Simulator (Roblox)

> Người viết: Hoàng Thuận - 12/2026 - Góc nhìn: người chơi lâu năm, phân tích theo hướng Product

## 1. Tóm tắt trong 3 dòng
- **Thể loại:** tower defense co-op (tối đa [4] người), trận dài khoảng [20–40] phút.
- **Vì sao giữ chân người chơi:** thua thì biết rõ vì sao, nên muốn chơi lại ngay; ngoài trận luôn có một tháp mới để cày.
- **Vấn đề lớn nhất theo mình:** người mới phải cày quá lâu mới có tháp đủ mạnh cho các chế độ khó, nên dễ bỏ giữa chừng.

## 2. Core loop: hai vòng lồng nhau

<img width="4808" height="2112" alt="image" src="https://github.com/user-attachments/assets/92055853-6c8c-4b15-9986-4841aaa00d14" />

- **Vòng trong** tạo cảm giác "thắng nhờ quyết định của mình": chọn đặt tháp ở đâu, nâng cấp lúc nào, để dành tiền hay tiêu ngay.
- **Vòng ngoài** tạo lý do để quay lại ngày mai: tháp tiếp theo, chế độ khó tiếp theo.
- **Điểm nối giữa hai vòng là loadout 5 tháp.** Mỗi tháp mới mở khoá làm thay đổi chiến thuật của vòng trong, nên phần thưởng ngoài trận không chỉ là con số mà là một cách chơi mới.

## 3. System map

| Hệ thống | Đầu vào | Đầu ra | Nối với |
|---|---|---|---|
| Đặt tháp và vị trí | Tiền trong trận | Sát thương, tầm bắn | Wave, boss |
| Nâng cấp | Tiền trong trận | Tháp mạnh hơn | Thời điểm: nâng sớm hay đặt thêm |
| Farm (tháp kiếm tiền) | Tiền và vị trí đầu game | Tiền cho giữa và cuối game | Phân vai khi chơi co-op |
| Wave và boss | Độ khó của chế độ | Áp lực, thắng hoặc thua | Mọi hệ thống trong trận |
| Tiến triển ngoài trận | Coin, gems, EXP | Tháp mới, chế độ mới | Loadout |
| Co-op | 2–4 người chơi | Phân vai, chia việc | Farm, phòng thủ |

**Nhận xét:** hệ thống **farm** là chỗ hay nhất về mặt thiết kế. Nó tạo ra một đánh đổi rõ ràng: đầu game tiêu tiền để phòng thủ cho chắc, hay đặt tháp farm để mạnh về sau. Khi chơi co-op, đánh đổi này biến thành **phân vai**: một người lo phòng thủ đầu game, một người lo farm.

## 4. Economy: nguồn vào và nguồn ra

| Loại tiền | Nguồn vào (faucet) | Nguồn ra (sink) | Vai trò |
|---|---|---|---|
| Tiền trong trận | Hạ quái, qua wave, tháp farm | Đặt tháp, nâng cấp | Ra quyết định trong trận, reset mỗi trận |
| Coin | Thắng trận, [nhiệm vụ] | Mở khoá tháp thường | Tiến triển cơ bản |
| Gems | Thắng chế độ khó (Hardcore: 300 gems/trận) | Tháp đặc biệt | Mục tiêu dài hạn cho người chơi giỏi |
| EXP | Chơi trận | Lên cấp, mở khoá theo cấp | Nhịp tiến triển chung |

## 5. Vấn đề và đề xuất

### Vấn đề: đường cong tiến triển của người mới quá dốc
- **Triệu chứng:** người mới phải chơi khá lâu ở các chế độ dễ, thưởng thấp, mới mở khoá được tháp đủ mạnh để thử chế độ khó.
- **Giả thuyết:** khoảng trống giữa chế độ thường và chế độ khó quá lớn, nên người chơi mất động lực trước khi tới được vòng ngoài hấp dẫn nhất (tháp mới → thay đổi chiến thuật).

### Đề xuất
1. **Tháp mạnh đầu tiên đến sớm hơn:** thêm phần thưởng một lần cho các cột mốc của người mới, ví dụ lần đầu thắng mỗi chế độ, đủ để mở khoá một tháp chiến thuật trong khoảng 5 trận đầu.
2. **Chế độ bắc cầu:** cho người mới cùng phòng với người chơi lâu ở chế độ khó hơn. Người mới được kéo, người cũ có lý do để chơi cùng.
3. **Gợi ý loadout sau khi thua:** màn hình kết thúc trận chỉ ra wave nào bị lọt và loại tháp nên thử. Cách này khuếch đại đúng điểm mạnh - thua là biết vì sao.

### Đo bằng gì
| Chỉ số | Vì sao |
|---|---|
| % người mới thắng chế độ thứ hai trong 7 ngày đầu | Đo trực tiếp nút thắt |
| Thời gian đến khi mở khoá tháp mới đầu tiên | Đường cong tiến triển có thoải hơn không |
| Retention D1 / D7 của người mới | Kết quả cuối cùng |
| Tỉ lệ trận co-op có người mới | Đề xuất 2 có hiệu quả không |

Cách thử: A/B test đề xuất 1 trên người chơi mới. Giữ nguyên nếu D7 tăng mà người chơi lâu không cày nhanh hơn một cách bất thường, tức là economy dài hạn không bị phá.

## 6. Điều mình học được cho game của mình
- Phần thưởng tốt nhất là phần thưởng **thay đổi cách chơi**, không chỉ cộng thêm chỉ số.
- Mỗi trận thua phải cho người chơi biết **mình sai ở đâu**, thì họ mới muốn chơi lại thay vì bỏ game.
- Mục tiêu dài hạn phải có **bậc thang cho người mới**, nếu không thì vòng ngoài hấp dẫn nhất chỉ người chơi giỏi mới chạm tới được.
