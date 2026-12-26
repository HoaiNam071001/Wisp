# Nhật ký

Chỉ thêm dòng bằng `>>`: `- **YYYY-MM-DD** – <việc>. <kết quả kiểm tra>.`

- **2026-11-15** – Lập plan Wisp làm trình duyệt chuẩn cho Ghosthand (docs/plan/), thêm CLAUDE.md + skill dự án.
- **2026-11-15** – Thêm `npm run dev` (scripts/dev.js): tự bỏ ELECTRON_RUN_AS_NODE, dữ liệu riêng `.dev-data/` để không đụng Wisp.app đã cài; cập nhật README, CLAUDE.md, skill test-after-change. npm run check / npm test OK; đã chạy thử `npm run dev` trên macOS (dữ liệu vào .dev-data/), chưa thử Windows.
- **2026-11-15** – Kế hoạch (người dùng yêu cầu): Wisp là một trình duyệt, một chế độ; Flash cấu hình theo trang (icon thanh địa chỉ + Cài đặt → Flash), trang Flash tự mở bằng engine Flash (Electron 11) đi kèm. Sửa decisions, bước 01/04/05/07/08, CLAUDE.md, skill.
- **2026-11-15** – Bước 03 (đang làm): tách main.js (1886 → 102 dòng) thành module theo việc, test urls / allowlist; chờ người dùng thử tay (checks.md mục 03).
- **2026-11-15** – Bước 03: Claude tự thử app dev (tab, menu ⋮ + zoom, lịch sử, Bảng kiểm tra, Flash nạp, khôi phục tab) – qua; còn game / Ruffle / Windows chờ người dùng.
- **2026-11-15** – Bước 03: người dùng vào game cf4vn.bar trên bản dev mới – Flash, ping, âm thanh tab chạy.
- **2026-11-15** – Bước 01 (đang làm): cổng Ghosthand – server WebSocket 127.0.0.1 + token (ghosthand.json 600), agent trong preload (chép cách tìm của Ghosthand), 20 lệnh tab / đọc / thao tác / chờ; test selector (dữ liệu chung Ghosthand) / protocol / keys / info-file; npm run check + test OK; scripts/ghosthand-client.js 20 wiki 20/20; Google bị CAPTCHA trên Chromium 87 → chờ bước 04.
- **2026-11-15** – Bước 01: công tắc Cổng Ghosthand (menu ⋮ + menu hệ thống) + chip toolbar / ngắt (mã 4000); lệnh select (typeahead thật), check, settle, frameRect, subscribe (navigate / popup / download / dialog qua debugger domain Page) + dialog; outline một lượt (1,6 s → 162 ms, 810 selector đúng); thao tác tab nền chạy. npm run check + test OK, thử trên app dev; còn screenshot fullPage + Google 20 lần → bước 04; chờ thử tay công tắc / chip.
- **2026-11-15** – Bước 01: iframe khác nguồn (agent mỗi frame, page-call ghép, frame-layout có test), shadow DOM mở, popup = tab; tắt site isolation Electron 11. npm run check + npm test OK; thử trang iframe lồng 3 tầng + shadow trên app dev OK, wiki 5/5 ok; chưa thử tay game Flash.
- **2026-11-15** – Bước 02: cổng Wisp thêm find scope/brief/covered/hidden, focused, type không đích, sự kiện dialog closed; Ghosthand (bước 62) backend internal/wisp + Cài đặt Trình duyệt. npm run check + npm test OK; 11/11 mẫu web sân thử chạy trên Wisp dev; chưa thử tay trong app Ghosthand.
- **2026-11-15** – Phát hành Wisp 2.3.0 (tag v2.3.0 từ main): mac zip + sha256, dmg, Windows setup.exe + sha256 (build trên mac). Bản đóng gói chạy thử: cổng mở, ghosthand-client 3/3 ok.
- **2026-11-16** – Kế hoạch (người dùng yêu cầu): bước 09 đổi phím (key remap) toàn cục, cấu hình trong Cài đặt, không đổi ở thanh địa chỉ.
- **2026-11-16** – Bước 09 đổi phím: keyremap.js (thuần + test), keyremap-main.js, cửa sổ keys.html; chờ thử tay với bàn phím thật.
- **2026-11-16** – Phát hành 2.4.0 (đổi phím, bước 09): dmg + mac.zip + win-setup.exe kèm sha256.
- **2026-11-16** – Bước 10 vòng tròn tiến độ việc nền (người dùng yêu cầu): progress-tasks.js + nút #task trên thanh công cụ.
- **2026-11-16** – Phát hành 2.4.1 (sửa cửa sổ Đổi phím + vòng tiến độ, bước 10): dmg + mac.zip + win-setup.exe kèm sha256.
- **2026-11-16** – Kế hoạch (người dùng yêu cầu): bước 11 đăng nhập Google + đồng bộ qua Drive appDataFolder (cấu hình, dấu trang, lịch sử, cookie game mã hoá), đăng nhập qua trình duyệt hệ thống.
- **2026-11-16** – Kế hoạch (người dùng yêu cầu): nút tài khoản đồng bộ là avatar tròn góc phải thanh công cụ như Chrome (bước 11).
2026-11-16 hiệu năng: cờ GPU/không hãm nền (main.js), tuỳ chọn chất lượng vẽ Flash (flash/quality*.js), chờ thử tay
- **2026-11-16** – Phát hành 2.4.2 (hiệu năng: cờ GPU, không hãm tiến trình nền, tuỳ chọn chất lượng vẽ Flash): dmg + mac.zip + win-setup.exe kèm sha256.
- **2026-11-17** – Bước 04: vỏ app lên Electron 45.3.3, engine Flash (Electron 11, gói `electron-flash`) chọn tự động theo flashSites, đóng gói mac x64 thử được; google 20/20 qua cổng Ghosthand
- **2026-11-17** – Bước 04: cửa sổ Cài đặt → Flash (danh sách trang, plugin, mms.cfg, log); gọn menu Flash cũ
- **2026-11-17** – Bước 04: cửa sổ engine Flash có thanh công cụ (tải lại / Ruffle / Tắt Flash), game chuyển sang BrowserView
- **2026-11-17** – Bước 04: tab trang Flash hiện trang chờ có nút mở game; tab ↔ cửa sổ Flash đóng theo nhau
- **2026-11-17** – Menu chuột phải trong tab (page-menu.js) gồm chuyển Flash theo trang
- **2026-11-17** – Bỏ nút Flash trên thanh địa chỉ (đổi Flash qua chuột phải / Cài đặt Flash)
- **2026-11-17** – Bỏ ô CPU / ping trên thanh địa chỉ (bảng Hiệu năng vẫn ở Bảng kiểm tra)
- **2026-11-17** – Engine Flash: đóng cửa sổ Flash không đóng tab chủ; bỏ nút Ruffle / Tắt Flash khỏi thanh cửa sổ Flash; trang chờ Flash thêm nút "Mở như web thường". check + test OK; chưa thử tay (docs/checks.md).
- **2026-11-17** – Chốt bỏ việc Ruffle trong engine Flash (docs/decisions.md, bước 04). Chỉ sửa tài liệu.
- **2026-11-17** – Bỏ hẳn Ruffle: xoá flash/ruffle.js, ruffle://, @ruffle-rs/ruffle, v1-ruffle/, chế độ Flash / Ruffle (MODE / wantedMode) và lựa chọn Ruffle ở menu / Cài đặt; engine chỉ còn web | flash; config cũ engine ruffle → flash. npm run check + npm test OK; chưa thử tay.
- **2026-11-17** – Menu chuột phải gọn: "Flash cho <domain>" + menu con → một mục đánh dấu "Chạy bằng Flash". check + test OK; chưa thử tay.
2026-11-17 04: Ghosthand nối engine Flash (tabs engine, frameRect, flash_page)
2026-11-17 04: screenshot fullPage, chip Cần Flash (.swf), thử arm64
2026-11-17 05: UA Chrome, popup giữ opener, quyền theo domain, tải file
- **2026-11-17** – Bước 05 Session: giữ session mặc định, thêm menu ⋮ "Xoá cookie và dữ liệu trang…" (browsing-data.js). check + test OK; chưa thử tay.
- **2026-11-17** – Bước 05: chặn file:// từ trang web (nav-policy.js), In trang Cmd/Ctrl+P; tách PDF / tìm trong trang / zoom theo trang thành việc ⬜. check + test OK; chưa thử tay.
- **2026-11-17** – Bước 05: tìm trong trang, xem PDF (viewer sẵn, thử bằng http local), zoom nhớ theo domain (site-zoom.js). check + test OK; Cmd+F / zoom chưa thử tay.
- **2026-11-17** – Bước 05: nút 'Mở bằng trình duyệt hệ thống', bộ trang thử (test/sites.json + scripts/sites-try.js; 8/8 ok trên app dev). check + test OK; đăng nhập Google thật chưa thử.
- **2026-11-17** – Bước 11: dấu trang (★, Cmd/Ctrl+D, wisp://bookmarks, bookmarks-store.js có tombstone cho đồng bộ). check + test OK; trang quản lý thử trên app dev, ★ / Cmd+D chưa thử tay. Phần Google (đăng nhập, Drive) chờ OAuth client ID.
- **2026-11-17** – Bước 11: Google Cloud (project ghosthand, OAuth client Desktop, scope drive.appdata + openid + email), PRIVACY.md, thư mục site/ cho Vercel, logo; ghi quyết định publish. Chưa viết google-auth.js (chờ Client secret + domain).
2026-11-17 bước 06: phía Wisp (agent pick, nút toolbar, sự kiện pick, lệnh pick / pickDone); còn phía Ghosthand
2026-11-24 bước 07: lệnh game {reload|mute|unmute|focus} (web + engine Flash)
2026-11-24 bước 07: game resize + frameRect báo hidden/window (engine Flash)
2026-11-24 bước 07 xong (phía Ghosthand: vùng tìm Khung game Wisp)
- 2026-11-24 Bước 09: xong – đổi phím chạy cả ở engine Flash (open / keyRemap qua giao thức); bỏ toast tiến độ cập nhật; review bước 07 (bảng lệnh game, SIZE_RANGE dùng chung, check searchArea game + element)
- 2026-11-24 Bước 11: sync-merge, sync-crypt, google-pkce, google-auth, token-store (+ test); chưa có UI / Drive
- 2026-11-24 Bước 11: sync-drive, sync-run, sync.js (config + dấu trang + lịch sử), nối main.js; test giả Drive
- 2026-11-24 Bước 11: nút tài khoản + cửa sổ Tài khoản (account-window / account.html), README 4c
2026-11-24 bước 11: đồng bộ cookie game (web + engine Flash, mã hoá, sessions.enc)
- 2026-11-24: Claude tự thử cổng Ghosthand trên dev: token sai / Origin → 401, stale_ref, not_found, screenshot fullPage 16000 px – qua; check + test xanh (117/117).
- **2026-11-24** – Kế hoạch (người dùng yêu cầu): bước 12 thanh dấu trang như Chrome (luôn hiện, Cmd+Shift+B, chưa thư mục, chỉ engine web); chưa code.
- **2026-11-24** – Kế hoạch (người dùng yêu cầu): bước 12 thêm việc nhập dấu trang từ Chrome (đọc file Bookmarks trên máy) + từ file HTML; chưa code.
- **2026-11-24** – Bước 12: nhập dấu trang từ Chrome / HTML + thanh dấu trang (order, kéo thả, ẩn / hiện Cmd+Shift+B, » ), tabs.toolbarHeight động. check + test 126/126 xanh; chạy dev thấy thanh đúng (43 dấu trang nhập thử); chưa thử tay kéo thả / chuột phải / đồng bộ.
- **2026-11-24** – Bước 12: thanh dấu trang dùng favicon thật (favicon-cache.js học khi mở trang, thử /favicon.ico, rơi về chữ cái màu); check + test xanh, chụp màn hình dev thấy icon Facebook / Figma / V-App.
- **2026-11-24** – Bước 13: popover thông tin trang (bấm khoá): kết nối, quyền theo trang đổi / đặt lại, xoá cookie + dữ liệu trang; tách popover.js dùng chung với Tài khoản. check + test 130/130 xanh; chưa bấm thử trên app (không điều khiển chuột được).
- **2026-11-24** – Bước 12: menu » có icon, nút Tất cả dấu trang; nút chọn element đổi màu khi đang chọn (bước 06). check + test 130/130 xanh; chụp màn hình thấy nút mới, chưa bấm thử menu.
- **2026-11-24** – Bước 12: dropdown » / Tất cả dấu trang chuyển từ menu hệ thống sang popover HTML nhỏ gọn có icon (bỏ favicon-image.js). check + test 130/130 xanh; chưa bấm thử.
- **2026-11-24** – Bước 12: dropdown dấu trang tối đa 10 mục + dòng "Hiện tất cả (n)". check + test xanh; chưa bấm thử.
- **2026-11-24** – Kế hoạch (người dùng yêu cầu): thêm bước 14 (tối ưu tốc độ / RAM), 15 (omnibox + tab nâng cao), 16 (riêng tư / an toàn) – học Chrome / Edge / Firefox / Brave / Arc; chờ người dùng chốt phạm vi.
- **2026-11-24** – Bước 14: tab ngủ, khôi phục tab lười, trang tab crash, log thời gian khởi động. check + test xanh; thử app dev: tab lười hiện mờ đúng. Chưa thử ngủ thật / crash thật.
- **2026-11-24** – Bước 15: gợi ý ô địa chỉ + tìm kiếm khi gõ chữ + chọn công cụ tìm kiếm, ghim tab, kéo đổi chỗ tab, Cmd+K. check + test 143/143 xanh; app dev mở không lỗi; chưa thử tay dropdown (không gõ phím giả được trên máy này).
- **2026-11-24** – Bước 16: chặn quảng cáo / tracker (toàn cục + theo trang), Sec-GPC, trang lỗi chứng chỉ / mạng, tab ẩn danh (không phải cửa sổ ẩn danh – tabs.js một cửa sổ). check + test xanh; thử app thật: trang lỗi badssl + tab ẩn danh OK. Chưa làm: chính tả, Picture-in-Picture.
- **2026-12-03** – Logo mới từ logo-hub (mark gốc + quả địa cầu ở giữa + huy hiệu đỏ hồng): build/icon.png, icon.icns, icon.ico; phát hành 3.2.0.
- **2026-12-26** – Logo mới từ logo-hub (hình tròn, quả địa cầu nổi trên mark chung mờ): build/icon.png, icon.icns, icon.ico; phát hành 3.2.1. check + test 149/149 xanh (Node 20); chưa thử tay.
