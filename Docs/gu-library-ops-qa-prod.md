# Gú's Library — Ghi chú vận hành QA / Prod

***Bản hợp nhất** — nguồn chân lý duy nhất, phải khớp về cả repo app, repo worker lẫn
Obsidian. File này dành cho huynh (và cả hai CC khi cần dựng lại) — không phải tài liệu cho Gú.*

- **App** *(Mac ghi dòng này)*: **Prod (máy Gú) = v1.47.0** (huynh báo đã cài, 2027-01-01, không
  ghi ngày cài cụ thể; APK `0a9eb17`; clip Tết đã chạy trên máy Gú) ·
  **main = v1.49.0** (tag `v1.49.0`, merge `d7ede90`: mỗi ngày một câu hỏi luật Tết ở màn Tìm
  tới hết 20/2/2027, gồm cả theme Tết của 1.48.0; APK nghiệm thu `fefe986` ở `releases/`, chưa lên
  máy Gú) ·
  cập nhật 2027-01-01

- **Worker** *(Atomman ghi dòng này)*: v0.20.2 (OCR trang ảnh: QA + Prod đã bật, tồn đã xong) · cập nhật 2026-10-08

> **Đồng bộ file này giữa hai repo — KHÔNG copy tay:** `scripts/sync-ops-doc.sh` (gộp 3 chiều
> với bản của repo bên kia, gốc so sánh tự dò) → xem diff, gỡ conflict nếu có →
> `scripts/sync-ops-doc.sh --publish` (commit ở đây + đẩy CÙNG bản sang repo kia + chép sang
> Obsidian nếu máy có cấu hình). Hai dòng trạng thái trên và §8.1/§8.2 mỗi máy chỉ ghi phần
> của mình — hai bên sửa cách nhau ít nhất một dòng thì git tự gộp, không ra conflict.

> **Prod đã có người dùng thật.** Gú đang dùng hằng ngày trên máy của Gú. Mọi thay đổi
> chạm Prod từ đây tính là chạm vào công cụ học của một người thật, không còn là sân tập.

## 1. Nguyên tắc gốc

- App local-first, không backend → **"môi trường" = folder kho nào + cụm Syncthing nào**,
  không phải tầng app. Không có build flavor riêng — cùng một APK chạy cả QA lẫn Prod,
  khác nhau duy nhất ở folder kho được chọn trong Cài đặt.
- App **agnostic tên/ID kho** từ v1.2.1 (badge query theo device, đã xóa hằng số kho cứng).
  Mọi cấu hình môi trường nằm ở Syncthing + worker, không nằm trong code app.
- **Không share chéo** hai kho: máy test không thấy kho Prod, máy Gú không thấy kho QA.

## 2. Sơ đồ hiện trạng

| | QA | Prod |
|---|---|---|
| Folder trên Atomman | `D:\GuLibrary\kho` | `D:\GuLibrary-Prod\kho` |
| Folder-ID Syncthing | `gu-library-kho` | `gu-library-kho-prod` |
| Máy trong cụm | Z Flip 4 · S22 Ultra · Z Fold 3 · **UBS1** · **dGen1** (máy test) | Galaxy Tab S9 (SM-X710) · S20 FE · Z Flip 6 (máy Gú) |
| Archive nguồn + backup sidecar | sibling ngoài cây sync (`…_archive\`, chi tiết §3) | sibling ngoài cây sync (`…_archive\`, chi tiết §3) |

- Tách ở **cấp cha** (`GuLibrary-Prod\kho`, không phải `kho-prod` cạnh nhau) — cô lập
  `.stversions/`, `_worker.log`, archive; worker trỏ rạch ròi, khó copy nhầm.
- **Atomman** = anchor node 24/7 (Syncthing chạy dạng Windows service). Android dùng
  Syncthing-Fork (Catfriend1).
  **ĐỔI TÊN 05/09: trước gọi là "mini PC", nay dùng đúng tên máy — Atomman.** Đã đổi trong 5 tài
  liệu sống (`design-spec`, `syncthing-setup`, `phase1-build-brief`, ops doc này,
  `worker-tmp-normalization`). **CỐ Ý KHÔNG đổi:** `CHANGELOG.md` và `Docs/superpowers/plans/*`
  (bản ghi lịch sử, giữ nguyên chữ lúc viết), và **định danh trong code** (`MINIPC`, `minipcId`,
  `KEY_MINIPC`) — riêng `st_minipc_id` là **khoá lưu Preferences**, đổi là mọi máy mất cấu hình
  Syncthing đã lưu. Chuỗi hiện trên màn hình app vẫn đang là "mini PC", chưa đổi.
- **Hai máy test dùng luân phiên từ 05/09 — KHÁC LỚP NHAU, số đo KHÔNG suy sang nhau được:**

  | | UBS1 | dGen1 |
  |---|---|---|
  | serial | `UBS1240902002011` | `dG1408299JIT` |
  | model | Unisoc T616 (ums9230) | alps `k6789v1_64` (MediaTek) |
  | Android | 14 | **15** |
  | RAM | **5,89 GB** | **7,59 GB** |
  | Màn | 720×1600 @320dpi (360dp dọc) | **720×720 VUÔNG** @240dpi (**480×480 dp**) |
  | WebView | `com.google.android.webview` (bản mới) | **`com.android.webview` 124 (AOSP, cũ)** |

  → **Đo bộ nhớ phải ghi rõ máy nào.** Mọi số v1.37/v1.38 trước 05/09 đều là UBS1.
  → dGen1 là máy DUY NHẤT có màn **vuông** — ca bố cục không máy nào khác phủ được.

## 3. Worker

- **Một tiến trình, quét tuần tự cả 2 kho** (`-KhoRoot` tách phẩy) — nguyên tắc cứng,
  KHÔNG chạy song song để tránh LibreOffice headless khóa profile.
- Scheduled Task `GuLibraryWorker` mỗi 3 phút, chạy `pythonw` (không cửa sổ).
  Task Scheduler tự lo restart sau reboot — không có daemon để chăm.
- Quan sát: `<kho>\_worker.log` (RotatingFileHandler 1MB×3, `_`-prefix nên app bỏ qua,
  `.stignore` giữ local). **Mỗi kho một log riêng**, mỗi dòng gắn nhãn kho
  (`[GuLibrary]` / `[GuLibrary-Prod]`) — soi Prod vs QA không lẫn. Console không hiện
  gì là **bình thường**.
- **`.venv` PHẢI dựng trên Python cài thường (python.org), KHÔNG dùng Python bản Microsoft
  Store** — bài học từ các khoảng trống 33 phút / 1 giờ 3 phút trong `_worker.log` từ 01/09.
  Python Store chạy mọi tiến trình trong một "Desktop AppX container" chung theo user: đang có
  một tiến trình chạy tay trong phiên đăng nhập (`pytest`, script, phiên Claude…) đúng lúc task
  kích hoạt → task S4U bị từ chối vào container (`AppModel-Runtime/Admin` sự kiện 208/212,
  `0x80070005`) → launcher `pythonw.exe` **treo** tới khi `ExecutionTimeLimit` diệt sau 30
  phút, `IgnoreNew` bỏ mọi lần kích hoạt giữa chừng. Không phải do tải CPU. **Đã sửa
  04/10:** `.venv` dựng lại trên Python 3.11.9 python.org cài cho riêng user
  (`%LOCALAPPDATA%\Programs\Python\Python311`, không Admin); đường dẫn task không đổi. Thử lại
  đúng điều kiện cũ (giữ Python Store chạy tay vắt qua lần kích hoạt) → không kẹt. `.venv`
  cũ để ở `D:\Project\_backup\Gu-Library-Worker.venv-store-20261004` (xoá được khi yên tâm).
  Dấu hiệu tái phát: khoảng trống đúng 33:00 giữa hai dòng `scan starting`.
- **OCR trang ảnh (v0.20.0) — BẬT RIÊNG TỪNG KHO, không cần đăng ký lại task.** Công tắc:
  file `<kho>_ocrcache\ocr.json` = `{"enabled": true, "workers": 2}` (thư mục anh em với
  `kho_archive`, ngoài Syncthing); không có file = tắt, không ghi log. Chạy **sau** bước nhập
  mỗi vòng, ngân sách ~120 s (`--ocr-budget`) nhưng **chỉ khởi trang mới trong 75 s đầu**
  (v0.20.2 — ảnh báo OCR hai lần mất 60–90 s/trang, chừa biên để vòng luôn xong trước
  ~165 s, không bỏ lần kích hoạt kế), hết giờ thì vòng sau làm tiếp; tài liệu Gú đã
  mở được làm trước (đọc sâu nhất trước). Engine Tesseract 5.4 + `vie` bản best, cài không
  Admin ở `%LOCALAPPDATA%\Programs\Tesseract-OCR`; thiếu → `ocr skipped: …` 1 dòng/vòng,
  nhập file không ảnh hưởng. Mỗi tài liệu ghi sidecar **đúng một lần** khi đủ trang (cache
  trang ở `<kho>_ocrcache\pages\`), trang hụt giữ nguyên câu đánh dấu, unit OCR mang
  `"ocr": true`. Muốn OCR lại một tài liệu: xoá file của nó trong `pages\`. Tắt khẩn: đổi
  `"enabled": false` hoặc xoá `ocr.json`.
- File nặng (PDF scan jpx/DPI cao) được chuẩn hóa ~0.8s/trang → một quyển lớn có thể
  kéo một vòng quét dài vài phút, kho còn lại trễ tối đa một vòng, tự lành vòng sau.
  PDF có text layer / scan nhẹ sẵn **KHÔNG** bị chuẩn hóa.
- **Ảnh trong `_inbox/` (v0.12.0):** file ảnh (`.jpg/.jpeg/.png/.webp/.gif/.bmp/.tif/.tiff`)
  → **mỗi ảnh thành một PDF 1 trang riêng**, khổ trang = tỉ lệ ảnh (ảnh ngang → trang
  ngang, không ép dọc), **KHÔNG bao giờ gộp** nhiều ảnh. Nhúng lossless (giữ nét); ảnh
  nặng thì tái dùng chuẩn hóa 150dpi như scan. Ảnh gốc = nguồn đã tiêu thụ (pixel đã nằm
  trong PDF, Gú giữ bản trên điện thoại) → **xóa, KHÔNG archive**. Sidecar ảnh hợp lệ
  nhưng rỗng text (`IMAGE_PAGE_MARKER`, không OCR).
- **Khu archive sibling `…\kho_archive\`** (vd `D:\GuLibrary-Prod\kho_archive\`, ngoài
  Syncthing) giữ ba loại nội dung: (a) bản gốc PDF scan nặng trước chuẩn hóa (v0.10.0),
  (b) gốc `.doc`/`.ppt` (OLE cũ) sau khi convert (v0.13.0), (c) `_sidecar_backup/` — bản
  sidecar trước khi `reslide` ghi đè (v0.14.0), (d) `_sidecar_backup_vni/` — bản trước khi
  `vnifix` ghi đè (v0.15.0). Trùng tên → suffix `(n)`, không đè.
  `.docx`/`.pptx` + ảnh **KHÔNG** vào archive; **PDF gốc chỉ vào archive khi bị re-raster**
  (scan nặng, nhánh (a)) — PDF thường thì không. Dọn tay định kỳ nếu đầy đĩa, không có gì
  tự xóa. Thực đo 2026-09-05: QA 12 nguồn OLE + 12 PDF scan; Prod 6 nguồn OLE + 4 PDF scan.
- **`reslide` — dựng lại cấu trúc slide (v0.14.0), chạy TAY, không nằm trong vòng 3 phút:**
  `python -m gu_library_worker.reslide --kho "D:\GuLibrary\kho" --kho "D:\GuLibrary-Prod\kho"`
  → **mặc định DRY-RUN**, chỉ báo; thêm `--apply` mới ghi. Gom các `paragraph` không nhãn
  của sidecar gốc-`.ppt` lại theo `page` thành một unit `slide` mỗi trang. **`page` bê
  nguyên từ unit cũ** — không tính lại, không convert lại PDF; sai bất kỳ điều kiện an
  toàn nào (page vượt `pageCount`, `validate_sidecar` bẩn) thì **bỏ qua, giữ sidecar
  degrade**. Sidecar cũ copy sang `_sidecar_backup/` trước khi ghi. Idempotent — chạy lại
  ra `targets=0`. Ghi log vào `<kho>\_worker.log` như pass thường.
- **Chuẩn hóa text lúc nuốt file — TỰ ĐỘNG, mọi định dạng (v0.16.0).** Worker tự sửa hai
  lỗi làm search không tra được dù chữ nhìn vẫn bình thường: (a) **font cũ VNI-Times**
  (`MIEÃN, GIAÛM` — gõ "miễn giảm" không khớp), (b) **dấu tiếng Việt bị tách rời**
  (`i` + dấu sắc tổ hợp thay vì `í`). Chạy **sau mọi nhánh reader và sau khi neo trang**,
  áp cho `.pdf` / `.docx` / `.pptx` / `.doc` / `.ppt` / ảnh như nhau. *(v0.15.0 chỉ cắm ở
  nhánh `.doc`/`.ppt` nên tài liệu PDF/docx/pptx cùng lỗi vẫn lọt — đã vá ở v0.16.0.)*
  **Không cần nhờ ai sửa tay nữa** với tài liệu thêm mới từ đây.
- **`vnifix` — vá ngược tài liệu ĐÃ nằm trong kho (v0.15.0, mở rộng v0.16.0), chạy TAY,
  ngoài vòng 3 phút:** `python -m gu_library_worker.vnifix --kho "D:\GuLibrary-Prod\kho"`
  → **mặc định DRY-RUN**, thêm `--apply` mới ghi. Làm đúng việc mà pipeline làm lúc nuốt
  file (VNI + NFC), nên chạy sau một lượt nhập sẽ ra `targets=0`. Tên module giữ `vnifix`
  từ v0.15.0 nhưng phạm vi giờ là **chuẩn hóa text nói chung**, không riêng VNI. **Chỉ
  `text` đổi** — `page`, `bbox`, `label`, `path`, metadata bê nguyên, nên neo trang không
  thể xê dịch. Từ chối ghi nếu làm rỗng unit, đổi số từ, đổi danh sách `page`, hoặc
  `validate_sidecar` bẩn. Backup vào `_sidecar_backup_vni/` (**tách khỏi**
  `_sidecar_backup/` của `reslide` — thư mục đó giữ bản trước-khi-gom-slide, không được
  đè). Idempotent. **Bỏ qua mọi unit `ocr: true` (v0.20.1)** — chữ OCR luôn là Unicode,
  giải mã VNI lên nhiễu OCR chỉ đổi nhiễu này thành nhiễu khác.
- **Hai task hạ tầng riêng (v0.11.0 — ĐANG CHẠY, độc lập với `GuLibraryWorker`, chết
  độc lập):** `GuLibraryPrintSync` (mirror `_print/` Prod → `gdrive:GuLibrary/Di-in`
  mỗi ~15 phút) và `GuLibraryBackup` (CN 03:00 — robocopy snapshot → `rclone sync` lên
  `gdrive:GuLibrary/Backup`). Register bằng `scripts\register-ops-tasks.ps1` (Admin).
  Log riêng, **NGOÀI kho**: `D:\GuLibrary-Prod\_print-sync.log` và `_backup.log`. rclone
  cài user-scope (winget), remote tên `gdrive`, config OAuth ở `%APPDATA%\rclone\rclone.conf`.
- **Cảnh báo qua Zalo (v0.17.0 → v0.19.0)** — bot Zalo nhắn thẳng cho huynh, không cần
  mở log. Code ở `scripts\notify.ps1`, cả hai task hạ tầng đều gọi tới.

  | Tin | Khi nào |
  |---|---|
  | "Đã backup xong rồi nha huynh!" | Sau **mỗi** lượt backup Chủ nhật — đây là nhịp tim: **Chủ nhật không thấy tin = có chuyện**, kể cả khi chính kênh cảnh báo đã chết |
  | ⚠️ … đang bị lỗi | print-sync lỗi liên tục **≥ 2 giờ** (còn lỗi thì nhắc lại mỗi 24 giờ); backup lỗi là báo ngay. Tin ghi rõ **nguyên nhân + cách xử lý + lỗi gốc** |
  | ✅ … đã chạy lại bình thường | Lần chạy được đầu tiên sau một tin ⚠️ |
  | ✅ … nhưng không gửi được cảnh báo | Đã lỗi đủ lâu mà tin ⚠️ không gửi đi được — thường do chính mini PC mất mạng |
  | 🔌 Mini PC đã ngừng chạy từ… đến… | Lượt print-sync trước cách **> 60 phút**. Kèm giờ khởi động Windows để phân biệt *đã khởi động lại* (cúp điện, treo phải bật lại, Windows Update) với *không khởi động lại* (sleep, task bị tắt) |

  - **Mini PC không tự báo được lúc đang mất mạng/mất điện** (chính nó là người gửi tin)
    — hai tin cuối là **báo bù khi có lại**. Muốn biết *ngay trong lúc* sự cố thì phải có
    máy canh bên ngoài (healthchecks.io…); đã cân nhắc, chưa làm vì hàng đợi in chậm vài
    giờ không sao.
  - **Câu chữ (tiếng Việt) nằm ở `scripts\notify-messages.json`, không nằm trong code** —
    sửa thoải mái. Danh sách `errors` (regex, khớp mục đầu tiên) dịch lỗi thô sang lời
    thường: mất mạng, hết hạn đăng nhập Google, bị giới hạn tốc độ, Drive đầy, lệch giờ,
    thiếu rclone/config, ổ đầy, robocopy lỗi. Tin ghi "Lỗi lạ" (`error_unknown`) → thêm
    một mục vào `errors`.
  - **Config (chứa token, NGOÀI repo):** `%APPDATA%\GuLibrary\notify.json`
    (`provider` = `zalo`/`telegram`, `token`, `chat_id`). Không có file = tắt cảnh báo,
    task chạy y như cũ. State cạnh log: `_print-sync.state.json`, `_backup.state.json`.
  - **Setup / gửi thử:** `scripts\notify-setup.ps1` (thêm `-Test` để chỉ gửi thử). Lấy
    `chat_id` qua `getUpdates`: **phải nhắn bot đúng lúc script đang "Waiting for a
    message"** — Zalo chỉ trả tin đến *trong lúc* đang chờ, tin nhắn trước đó không thấy.
  - Cảnh báo hỏng → log `WARN notify failed`, **không bao giờ làm task fail**.
  - **Không có giới hạn 7 ngày (đã thử 08/10/2026).** Zalo OA chỉ được tự nhắn trong 7
    ngày kể từ lần cuối người dùng nhắn; Zalo Bot thì không: 9 ngày sau lần nhắn bot cuối
    (29/09), tin bot tự gửi vẫn tới. **Không cần nhắn bot định kỳ**, nhắn bot thoải mái.
  - **Dùng chung bot cho việc khác** (SquarePilot trên Mac dùng để duyệt bài):
    `Docs/zalo-bot-guide.md`. Worker chỉ *gửi*, không đọc update → bên kia được độc quyền
    `getUpdates`/webhook; muốn chạy lại `notify-setup.ps1` thì tắt phần nhận bên kia trước.
- **Cả 3 Scheduled Task chạy principal S4U** (run-whether-logged-on-or-not) → sống lại
  sau reboot **không cần ai logon**, và headless (session 0, không cửa sổ). Đây chính là
  cái làm "reboot tự dậy" ở §4/§6 thành sự thật. Đổi/thêm task phải giữ S4U; các
  register script đã set sẵn.

## 4. Dựng máy mới vào cụm (hoặc dựng lại từ đầu) — 6 bước

1. **Folder:** trên Atomman, tạo (hoặc xác nhận) folder kho đúng cấp cha riêng
   (`D:\GuLibrary\kho` hay `D:\GuLibrary-Prod\kho`).
2. **Syncthing Atomman:** Add Folder với folder-ID đúng bảng trên; kiểm `.stversions`
   (simple versioning) bật — đây là lưới M8.
3. **Máy Android mới:** cài Syncthing-Fork → trao đổi device-ID với Atomman → share
   ĐÚNG MỘT folder (QA hoặc Prod, không bao giờ cả hai) → chờ sync xong lượt đầu.
4. **Worker:** *(Atomman mới — dựng môi trường trước:* cài Python 3.11+ **bản python.org
   (installer thường, cài cho riêng user được) — KHÔNG lấy bản Microsoft Store** (§3) — và LibreOffice,
   `git clone` repo worker, `python -m venv .venv` rồi `.venv\Scripts\python -m pip install
   -e .`; soffice auto-detect nên không cần sửa PATH — chi tiết README worker.*)*
   Nếu là kho mới, thêm đường dẫn vào `-KhoRoot` (tách phẩy) của Scheduled
   Task; chạy `scripts\register-task.ps1` (Admin) và **tin vào bước verify của nó** (nó tự
   `Get-ScheduledTask` kiểm trước khi báo thành công — bài học v0.7.9 báo-thành-công-giả).
   **Nếu dựng lại Prod** cần thêm 2 task hạ tầng: cài rclone + `rclone config` (remote
   `gdrive`, OAuth — xem README worker mục "Prod ops") rồi
   `scripts\register-ops-tasks.ps1 -KhoRoot "D:\GuLibrary-Prod\kho" -RcloneRemote "gdrive"` (Admin).
   **Kèm theo: sửa nguồn giờ ngay từ đầu.** Mặc định Windows chỉ có một nguồn giờ
   (`time.windows.com`) và nó hỏng trên Atomman → đồng hồ trôi → rclone sync chết (§6).
   Chạy lệnh `w32tm /config /manualpeerlist:...` ở §6 rồi kiểm bằng `/stripchart`.
5. **App (dựng + cài APK release, làm trên máy Mac):** bump version = sửa **1 chỗ**
   `versionName` trong `package.json` (`versionCode` tĩnh =2 ở build.gradle, không tăng vì
   sideload không cần). Dựng: `cd android && ./gradlew assembleRelease` →
   `app/build/outputs/apk/release/Gu-Library-<ver>-release.apk`; Gradle ghi đè chỗ này mỗi lần
   build, nên bản đã nghiệm thu chép ngay sang `releases/` ở gốc repo app (gitignored, chỗ cất APK
   duy nhất, trạng thái từng bản ở `releases/README.txt`). Keystore ngoài repo
   `~/keystores/gu-library/gu-library-release.jks`, credential `android/keystore.properties`
   (gitignored). Cài lên máy: release-đè-release **cùng keystore** không mất data;
   release-**đè-debug phải gỡ trước** (khác chữ ký → `install -r` báo lỗi). Rồi Cài đặt →
   Folder kho → chọn đúng folder qua SAF; kiểm badge "Đã đồng bộ" (dựa connected của
   device Atomman, không dựa tên kho).
6. **Smoke:** bỏ 1 file PDF qua đường Share vào một môn → thấy ⏳ → chờ vòng worker →
   thành tài liệu mở được. Thông chuỗi này = môi trường sống.

## 5. Backup & điểm không được mất

- **Keystore `gu-library-release.jks` + `keystore.properties`** = single point of no
  return. Mất là hết đường update app đã cài. Phải có bản ngoài máy Mac
  (cloud/USB/password manager) — kiểm lại định kỳ.
- **Schema sidecar** phải khớp thủ công ở **3 nơi**: repo app, repo worker, và tài liệu
  Obsidian. Không có cơ chế tự đồng bộ. Lệch một nơi = hỏng hợp đồng dữ liệu dài hạn,
  và sidecar là hợp đồng phục vụ cả những feature Phase 2 chưa viết. Sửa schema ở đâu
  thì phải sửa đủ ba, ngay trong cùng session.
  **Bản chốt phía worker: `Docs/gu-library-sidecar-schema.md`;** `validate_sidecar` kiểm
  đúng theo đó, gồm cả `bbox` (optional) và `IMAGE_PAGE_MARKER` cho PDF-ảnh. Nếu doc bên
  app mô tả sidecar, phải khớp đúng hai field này.
- **Kho Prod — chuỗi backup đang chạy (v0.11.0):** hàng tuần robocopy snapshot theo ngày
  vào `D:\GuLibrary-Prod\backup\` (giữ 4 bản gần nhất; snapshot **loại `.stversions`** cho
  gọn — chiều sâu thời gian là các bản-ngày, không phải version-history của Syncthing) →
  xong `rclone sync` folder backup lên Drive `GuLibrary/Backup` (offsite thật, vá ca
  mất-cả-cụm). Lưu ý trung thực: ransomware mã hóa local rồi nhịp sync kế chạy thì bản
  Drive bị đè theo, nhưng Drive trash + version history ~30 ngày vẫn là cửa lùi cuối.
  Mức này chấp nhận đủ. Mỗi lượt xong bot Zalo nhắn "Đã backup xong rồi nha huynh!" (§3)
  — **Chủ nhật không thấy tin thì đi kiểm**.
- **`_print/` (Prod) → Drive `GuLibrary/Di-in`, mirror mỗi ~15 phút** (chính là M9
  mức A, về sớm không cần đụng app/worker): folder Drive luôn = hàng đợi cần in hiện
  tại — Gú tick "Xong" là file rời cả Drive; share link viewer cho người in một lần
  là xong vĩnh viễn.
- `_reading-<deviceId>.json`, `.print.json` sống trong kho nên đi theo backup kho,
  không cần lo riêng.

## 6. Khi có biến — checklist chẩn đoán nhanh

- **App báo "Chưa thấy Atomman":** kiểm Syncthing Atomman đang chạy (service) + máy đó
  connected trong Syncthing UI. Từ v1.2.1 badge chỉ sai khi device thật sự mất kết nối.
- **App (Cài đặt) hiện version cũ sau khi update:** `versionName` được **nướng vào APK
  lúc build** (build.gradle đọc `package.json`), không đọc runtime → cài lại một APK dựng
  *trước* lúc bump sẽ vẫn hiện số cũ dù code mới. Không phải bug: dựng LẠI `assembleRelease`
  sau khi bump rồi cài đè (đã gặp thật v1.16.0→v1.17.0).
- **Biến thể NGUY HIỂM HƠN của cùng bẫy đó — hai APK KHÁC NHAU cùng mang một `versionName`
  (gặp thật 07/09):** sửa code sau khi đã dựng APK, rồi merge + tag mà **quên dựng lại APK**.
  Tag `v1.39.0` trên main CÓ chứa thay đổi, nhưng file APK nằm trên đĩa thì dựng *trước* đó và
  vẫn tên `Gu-Library-1.39.0-release.apk` → cài lên máy thấy **thiếu hẳn thay đổi vừa merge**,
  mà nhìn số version thì không tài nào biết. Ở đây là hàng "Đo hiệu năng (debug)" đã gỡ trong
  code nhưng vẫn hiện trên máy.
  **Luật giữ về sau: sửa code sau khi dựng APK thì BUMP version rồi dựng lại, đừng dựng đè cùng
  số.** Cách kiểm không cần cài: `unzip -p <apk> assets/public/assets/index-*.js | grep -c "<chuỗi>"`
  — soi thẳng chuỗi mong đợi trong bundle của chính file APK sắp đưa đi.
- **File kẹt ⏳ lâu:** mở `<kho>\_worker.log`. File đuôi lạ/tmp kẹt lại là *tín hiệu
  dọn tay theo thiết kế*, worker không tự xóa. Segment tiền tố độc → worker route về
  "Chưa phân loại" + WARNING trong log.
- **Ảnh (jpg/jpeg/png/webp) kẹt ⏳ không thành PDF:** app **nhận ảnh từ v1.19.0** (picker
  "Chọn file từ máy" + share từ Gallery), nhưng đóng ảnh→PDF là việc của **worker**. Env
  nào app nhận ảnh thì worker env đó **PHẢI biết xử ảnh TRƯỚC**, không thì ảnh nằm ⏳ vô
  hạn. Thứ tự deploy bắt buộc: worker-image lên Prod trước → verify → rồi mới đẩy app
  v1.19.0 sang máy Gú. **Lệch whitelist có chủ ý:** app CHỈ gửi `jpg/jpeg/png/webp`;
  worker (v0.12.0) xử được TẬP RỘNG hơn (thêm `gif/bmp/tif/tiff`) nhưng app cố tình chưa
  mở các loại đó (chọn hẹp cho chắc) → không phải bug. HEIC thì **cả app lẫn worker đều
  không nhận** (Samsung để "high efficiency" mới ra HEIC — Gú giữ JPG là an toàn). Cần
  nhập gif/bmp/tif thì chỉ việc nới whitelist app (worker sẵn sàng) — beat nhỏ.
- **Thấy folder `_inbox (1)`, `_inbox (2)`… ở gốc kho, hoặc danh sách môn RỖNG dù kho
  đầy:** đã gặp thật (2026-07-13, Flip 4, khi nhập nhiều ảnh liên tiếp). Gốc: `_inbox` bị
  worker/Syncthing xóa+tạo lại giữa loạt import → cache SAF stale → app tạo trùng
  `_inbox (k)`; snapshot cũ coi `_inbox (k)` là môn rồi throw → **môn hiển thị rỗng —
  DATA KHÔNG MẤT** (folder môn còn nguyên trên đĩa). **Đã fix ở app v1.19.0** (ensureDir
  dò cursor tươi + tự lành dedup; snapshot lọc `_`-prefix + try/catch từng môn) → không
  còn tái sinh `_inbox (k)`. Nếu môn vẫn rỗng sau churn cực đoan: DocumentsProvider của
  OS kẹt index tạm thời → **reboot máy** dọn (data còn nguyên). File trong `_inbox (k)`
  mồ côi (máy chưa lên v1.19.0) — worker chỉ quét `_inbox` → **dồn tay về `_inbox` rồi
  xóa folder rác** (giữ nguyên tiền tố `[Môn]`).
- **Thấy folder `<tên>-gu-case-<số>` ở trong môn/thư mục:** residue rất hiếm của đổi
  tên case-only (v1.25.1 đổi 2 bước qua tên tạm để né `(1)` — xem CHANGELOG). Chỉ đọng
  nếu app bị kill GIỮA hai bước rename. An toàn: đổi tên tay folder đó về tên đích (bỏ
  đuôi `-gu-case-<số>`). Không mất data — con bên trong còn nguyên.
- **Đổi tên môn/thư mục ra `… (1)`:** đã fix ở app v1.25.1 (đổi tên sang biến thể chỉ
  khác hoa/thường của chính nó). Nếu còn thấy `(1)` sau đổi tên → máy đó chưa lên v1.25.1.
- **Sync đứng, thấy file mồ côi `.syncthing.*.tmp`:** đã gặp thật trên Flip 4.
  **Không phải bug app/worker, không có fix code.** Syncthing tự hòa giải sau vài vòng.
  Chỉ theo dõi xem có tái diễn thành mẫu hình lặp lại hay không; nếu chỉ lẻ tẻ thì bỏ qua.
- **Nghi hai kho lẫn nhau:** kiểm từng máy Android chỉ share đúng 1 folder-ID;
  kiểm `-KhoRoot` của task đúng 2 đường dẫn.
- **Atomman vừa reboot:** không phải làm gì — service Syncthing + Scheduled Task (S4U)
  tự dậy. Chỉ kiểm nếu 15 phút sau file vẫn kẹt.
- **Nghi rclone chết:** hai task hạ tầng chết độc lập với worker — worker chạy ngon
  không nói lên rclone còn sống. Kiểm `D:\GuLibrary-Prod\_print-sync.log` / `_backup.log`
  và `Get-ScheduledTask GuLibraryPrintSync,GuLibraryBackup | Get-ScheduledTaskInfo |
  Select State,LastTaskResult` (LastTaskResult `0` = OK). Test auth tay: `rclone lsd gdrive:`.
  Từ v0.17.0 lỗi kéo dài sẽ tự báo qua Zalo (§3).
- **Nhận tin ⚠️ "… đang bị lỗi" trên Zalo:** làm theo dòng **"Cách xử lý"** trong tin;
  dòng "Lỗi gốc" là nguyên văn lỗi, dòng "Log" là file cần mở. Hay gặp nhất:
  *mất mạng* → thường tự hết, chờ tin ✅; *hết hạn đăng nhập Google* → trên mini PC chạy
  `rclone config reconnect gdrive:` rồi đăng nhập lại; *lệch giờ* → mục đồng hồ ngay dưới.
  Tin ghi **"Lỗi lạ"** → mở log, rồi thêm một mục vào `errors` trong
  `scripts\notify-messages.json` để lần sau tin tự giải thích.
- **Nhận tin 🔌 "Mini PC đã ngừng chạy…" hoặc "…không gửi được cảnh báo":** máy đã tự
  chạy lại, thường không phải làm gì. Kiểm thêm nếu: lặp lại nhiều lần (điện/mạng nhà
  chập chờn → cân nhắc UPS cho mini PC + router), hoặc báo *không khởi động lại* (máy bị
  cho sleep → tắt sleep trong Power Options; task bị tắt → `Get-ScheduledTask
  GuLibraryPrintSync` phải `Ready`).
- **Chủ nhật không thấy tin "Đã backup xong…":** kiểm theo thứ tự — (1) `_backup.log` có
  lượt chạy Chủ nhật không, `backup failed` gì; (2) kênh cảnh báo: `scripts\notify-setup.ps1
  -Test` + tìm `WARN notify` trong log; (3) mini PC có đang chạy không (đã cúp điện qua
  03:00 Chủ nhật thì task chạy bù lúc máy lên lại nhờ `StartWhenAvailable`).
- **`_print-sync.log` lặp `ERROR sync failed: ... NOTICE: Time may be set wrong` — file
  nằm trong `_print/` mà không lên Drive:** đã gặp thật (2026-09-21 → 09-26, 6 ngày không
  sync được lần nào). **Đồng hồ Atomman lệch**, không phải lỗi Drive/OAuth — `rclone lsl
  gdrive:` chạy tay vẫn exit 0. Hai lớp chồng nhau:
  1. *Gốc — đồng hồ trôi:* Atomman chậm **~5 phút 44 giây**, trôi ~3 s/ngày. Lần sync
     giờ thành công cuối là **11/06/2026**. `w32time` mặc định chỉ có **một** nguồn
     `time.windows.com,0x9` (poll thưa ~9 tiếng), và nguồn đó hỏng dai dẳng từ máy này:
     Event Log (System, nguồn `Time-Service`) lặp **ID 47** "peer is unreachable" và **ID
     134** "No such host is known" (DNS lúc mạng rớt ban đêm). Không có nguồn dự phòng →
     không sync được lần nào. *Giả thuyết, chưa chứng minh:* `time.windows.com` chỉ có IPv4,
     service gửi từ **cổng nguồn UDP 123**, và nhiều ISP/router chặn cổng này. `w32tm
     /stripchart` (cổng ngẫu nhiên) tới **cùng IP đó vẫn nhận được giờ**, còn service thì
     không. `time.google.com` đi được qua IPv6 nên chạy ngon.
  2. *Khuếch đại — script dừng vì một dòng cảnh báo:* `scripts\sync-print.ps1` đặt
     `$ErrorActionPreference = "Stop"` và gọi `rclone ... 2>&1`. Trên **Windows PowerShell
     5.1**, *bất kỳ* dòng stderr nào (kể cả NOTICE vô hại) cũng thành lỗi dừng script ngay
     → rclone bị cắt trước khi kịp sync. Dấu hiệu nhận biết: dòng ERROR **không có** tiền
     tố `rclone exit N :` (tiền tố này chỉ có khi rclone thất bại thật). **Đã vá ở v0.16.1**
     (cả `sync-print.ps1` lẫn `backup.ps1`): script chỉ phán theo exit code. NOTICE giờ
     hiện thành dòng `WARN rclone: ...` rồi vẫn `sync ok` → **thấy dòng WARN lệch giờ là
     tín hiệu đi chỉnh đồng hồ**, sync không còn chết vì nó.
  **Cách xử (Admin PowerShell):** thêm nguồn giờ dự phòng, bỏ kiểu poll thưa, rồi buộc
  sync ngay:
  `w32tm /config /manualpeerlist:"time.google.com,0x8 time.windows.com,0x8"
  /syncfromflags:manual /update; Restart-Service w32time; w32tm /resync /rediscover`
  (thêm `Set-Service w32time -StartupType Automatic` nếu service đang Stopped/Manual).
  Báo `no time data was available` thì đợi 10–20 giây rồi chạy lại `w32tm /resync
  /rediscover`. Dùng `/resync` trơn ngay sau khi vừa bật service thì chắc chắn gặp lỗi
  này, vì peer chưa được hỏi lần nào. **Kiểm (không cần Admin):** `w32tm /stripchart
  /computer:time.google.com /samples:2 /dataonly` → độ lệch phải cỡ `±00.0xs`; `w32tm
  /query /peers` → `time.google.com` có `Stratum: 1`. Nút "Sync now" trong Settings dùng
  chung service/nguồn này nên cũng hỏng theo khi nguồn hỏng — đừng tin nó để chẩn đoán.

## 7. Mô hình test cuốn chiếu (đã chốt 2026-07-03)

- **Giữ song song dài hạn, QA chạy trước Prod một phase:** vd Phase 2 phát triển/test
  trên QA (3 máy test) trong khi Prod của Gú vẫn ở Phase 1 ổn định. Chỉ khi phase mới
  chín trên QA mới đẩy sang Prod.
- Hệ quả: 3 máy test không gập lại trong tương lai gần.
- **Ràng buộc sống còn (giờ đã có hiệu lực thật):** máy Gú đang chạy Prod hằng ngày →
  **APK thử nghiệm tuyệt đối không sideload sang máy Gú.** Máy Gú chỉ nhận bản đã
  nghiệm thu đủ hai máy test.
- **Verify mỗi beat app có thêm bộ e2e (từ 08/10):** trước khi merge, chạy `npm run e2e` trên UBS1
  (APK cần kiểm đã cài) và ghi vào mục verify của beat trong §8.1 một dòng
  `e2e N/N đạt · thời gian · chi phí · model · app vX.Y.Z`. Trượt → đọc `e2e/README.md` (phân loại
  hạ tầng/hồi quy). Bộ e2e KHÔNG thay việc kiểm tay tính năng mới.
- **Lint là cổng cứng (từ 14/10):** `npm run lint` phải **0 lỗi** trước khi merge (cảnh báo được
  phép). Nợ cũ đã dọn ở beat lint sau 1.42.1; còn 10 cảnh báo có lý do ghi trong `eslint.config.js`
  (9 chỗ `set-state-in-effect`, 1 dependency của effect cảm ứng trong `PdfView`).
- **Ghi chú cho Pé mỗi lần phát hành (từ 1.42.0):** thêm một mục vào `src/whatsNew/notes.ts` (mới
  nhất đầu mảng) — lời thường, giọng huynh nhắn cho Pé, chỉ điều Pé thấy hoặc cảm được; đệ viết
  nháp, huynh duyệt câu chữ. `notes.test` ĐỎ nếu phiên bản trong `package.json` chưa có mục, và chặn
  từ kiểu code / chữ "Gú". Lần e2e đầu sau khi cài bản mới gặp bảng "Có gì mới" — `toTab` tự bấm
  "Đã hiểu".

## 8. Trạng thái mốc & việc còn treo

*Chia ba phần để hai máy không ghi đè lên nhau: Mac ghi §8.1, Atomman ghi §8.2.*

### 8.1 App *(Mac ghi)*

- App **v1.36.0** trên main, sạch, chỉ còn nhánh `main` (tag `v1.36.0`). Từ v1.19.0
  đến nay là **polish UI/UX + read-path thuần, KHÔNG coupling worker/hạ tầng mới** — deploy độc
  lập, không chờ worker: v1.20 breadcrumb bấm-nhảy-tầng · v1.21 ô nhập floating-label tự-vẽ (đồng
  nhất mọi WebView) · **M10 folder-level ĐÓNG TRỌN**: v1.22 đổi tên + v1.23 xóa môn/thư mục (đệ
  quy, chặn pending) + v1.23.1 empty-state panda khi thư mục bị máy khác xóa + v1.25.1 fix đổi-tên
  case-only ra `(1)` · v1.24 định vị cây sâu (phụ đề "Đang đọc dở" rút gọn `…` + avatar ô-màu-thuần) ·
  v1.25.0 toast phản hồi cho MỌI thao tác đơn (giọng Gú) · **v1.26.0 đổi read-path PDF** (base64→fetch
  qua WebViewLocalServer, stream content-URI trong renderer → mở được file nặng ~64MB, trả nợ OOM
  v1.4.1; guard `probeReadable` + body-rỗng → panda thay vì crash khi file move/xóa) · **v1.27.0
  split-screen Viewer MVP** (chia 50/50 trên/dưới, pane trên giữ trang + ghi reading-state, pane dưới
  tra cứu không ghi) · **v1.28.0 redesign Trang chủ "Tủ sách luật"** (kệ gỗ 3D + gáy da tint màu môn +
  nhấn-giữ-rút-sách menu + Book Press "Chưa phân loại" + card đọc-dở bìa-da mirror màu môn + "Đi in"
  xấp-giấy — reskin lớp trình bày, KHÔNG đụng reading-state/print/sync) · **v1.28.1 bảng màu
  môn thay trọn 6 màu cũ → 8 màu "sách luật"** (đa dạng hue, chỉ đụng `MON_PALETTE`; môn đã gán
  màu giữ nguyên vì `meta.color` explicit thắng) · **v1.28.2 fix Book Press tràn khung tủ**
  (nhồi kệ phải dùng bề rộng RENDER thật của press, không phải `spineWidth`).
  **TUYẾN B mở (áp tông nâu-giấy lên các màn còn lại, reskin thuần — KHÔNG đổi hành vi):**
  **v1.29.0 = B1** lớp hàng dùng chung `KhoRow` (Đi in · Trong Môn · sheet chọn đích cùng ăn) +
  vuốt trái bỏ chữ còn icon+màu (in nâu · xóa đỏ-đất · ⋯ xanh rêu) + màn Đi in có swatch màu môn
  ở header nhóm. **v1.30.0 = B2a** vỏ modal/sheet dùng chung (`GuSheet` + `SheetAction[]`, `GuDialog`)
  — dialog xóa · đổi tên · sheet ⋯ · đổi màu cùng một vỏ. **v1.31.0 = B2b(+B2b.1)** Trong Môn:
  breadcrumb ƯU TIÊN tầng đang đứng (cha co trước, chật thì dồn vào `…`; KHÔNG hạ cỡ chữ) + chế độ
  chọn-nhiều (thư mục mờ, không bấm) + hàng thư mục có vạch màu/icon-ô-nền/dòng phụ đếm con trực
  tiếp. **v1.32.0 = B2c** "Chọn hết / Bỏ chọn hết" (MỘT nút đổi nhãn; phạm vi = ĐÚNG tập đang hiển
  thị ở tầng đang đứng, **KHÔNG đệ quy**, không gồm thư mục). **v1.33.0 = B3(+B3.1)** màn Thêm ·
  sheet chọn môn–thư mục (cưỡi `GuSheet`, nút lùi vào `startSlot`) · màn Tìm · modal Sync · màn Cài
  đặt lên thẻ-rời. **v1.34.0 = B4a** Viewer RESKIN (header · thanh điều khiển + vạch tiến độ · vỏ
  split · icon chia-đôi đổi theo chế độ) — KHÔNG đụng read-path, KHÔNG đụng logic split.
  **Hai beat cuối là TÍNH NĂNG chứ không phải reskin:** **v1.35.0 = B4b** đổi tài liệu ngay trong
  split (nút "Đổi" trên vạch chia → `DocPicker` sẵn có; TUẦN TỰ: nhả tài liệu cũ HẲN rồi mới nạp
  mới → đỉnh vẫn 2 tài liệu, không phải 3). **v1.36.0 = B4c** thanh chia KÉO ĐƯỢC (Gú xác nhận 50/50 chưa đủ)
  + tay-nắm (B4a CỐ Ý chưa vẽ để khỏi hứa cử chỉ chưa có) — mỗi pane luôn ≥132px, tỉ lệ nhớ trong
  phiên và sống qua thao tác "Đổi", CỐ Ý không nhớ qua lần mở app sau. Kéo mượt nhờ gói cập nhật
  bố cục trong `requestAnimationFrame` (đo Flip 4, giáo trình 398 trang, kéo 30s: **687 khung ·
  giật 2.18% · p95 10ms**). Sau QA huynh: vạch mỏng lại **38→22px**, bỏ tên tài liệu khỏi vạch
  (tên là thứ đệ tự thêm ở B4b, không ai yêu cầu), **dày bằng nhau ở cả hai trạng thái**. Sàn 22px
  là theo VÙNG CHẠM để kéo, không theo chữ — nên KHÔNG đổi chữ "Đổi" sang icon (và
  `swapHorizontalOutline` đã có nghĩa "Chuyển file" ở chỗ khác trong app).
  **→ TUYẾN B KHÉP TRỌN.** Bảy beat liên tiếp (B1→B4c) không phải sửa ba lớp nền
  `KhoRow`/`GuSheet`/`GuDialog` và không đụng read-path — bằng chứng lớp nền chốt đúng ở v1.29.0.
  - **Còn treo sau B4c, CHƯA quy trách nhiệm:** **xoay ngang → pane trên hiện TRẮNG** (khung không
    vỡ; xoay về dọc thì nội dung trở lại). `PdfView` không bị B4c đụng (diff rỗng) và **layout
    ngang/xoay vốn nằm trong danh sách "CHƯA làm" từ v1.27.0** — đệ KHÔNG đối chứng với v1.34.0
    nên không khẳng định là hồi quy hay có sẵn. Muốn kết luận thì phải cài lại v1.34.0 và thử xoay.
  - **Feedback Gú đã chốt (khỏi hỏi lại):** pane trên ĐỌC / pane dưới TRA — giữ nguyên như app,
    giả định ban đầu đúng.
  - **CÁCH ĐO BỘ NHỚ CHO VIEWER (bắt buộc nhớ):** WebView chạy renderer ở **TIẾN TRÌNH RIÊNG**
    (`…:sandboxed_process0`) — chỗ chứa bytes PDF + canvas. `dumpsys meminfo com.gulibrary.app`
    CHỈ đếm tiến trình chính nên **thiếu 5–6 lần**. Luôn cộng cả hai: lấy pid renderer bằng
    `ps -A | grep sandboxed_process0` rồi `dumpsys meminfo <pid>`.
  - **Số nền máy 6GB @ v1.35.0** (chính+renderer): mở app 200 · đọc đơn 61MB 422 · split 61+20MB
    504 · sau 10 lần đổi 431 MB. **Ca nặng nhất kho** (trên 214.5MB + dưới 67MB) đỉnh **829 MB**,
    không crash, máy `status normal`. **Trôi ~0.68 MB/lần đổi (20 lần: +13 MB), TOÀN BỘ ở renderer;
    đã quy trách nhiệm: luồng CŨ cũng trôi cùng dải → là cache Chromium/pdf.js CÓ SẴN, không phải
    rò do B4b.** Còn treo theo dõi: rời Viewer về Home giữ ~135 MB so với lúc mới mở.
  - **File mồi test CÓ CHỦ ĐÍCH (đừng "sửa"):** `Chưa phân loại/Giám định pháp y, tâm thần.pdf`
    (scan JPEG2000/JPX) — huynh cố ý để trong kho QA để test ca pdf.js render TRẮNG. Thấy pane
    trắng với file này là ĐÚNG, không phải bug.
  - **ĐÃ XÁC NHẬN — GIỮ "Chọn hết / Bỏ chọn hết" (v1.32.0)** *(huynh hỏi Gú, 06/10: Gú có dùng).*
    Đây từng là mục **DUY NHẤT** của cả Tuyến B **không truy được về friction quan sát từ Gú** — nó
    đến từ prototype, không từ việc Gú kêu; hẹn theo dõi vài tuần, không dùng thì gỡ. Gú dùng thật →
    đóng sổ, không gỡ. Đường gỡ dưới đây chỉ còn để tham khảo.
    *Đường gỡ sạch (không gì khác phụ thuộc):* xoá `src/storage/selectAll.ts` + `selectAll.test.ts`,
    xoá khối `IonButtons slot="end"` trong nhánh `selectMode` của header `src/pages/FolderPage.tsx`,
    và 3 biến `visibleDocUris`/`allSelected`/`onToggleAll`. Chế độ chọn-nhiều (B2b) KHÔNG bị ảnh hưởng.
  - **Nợ `className="ion-padding"` VÔ HIỆU trên `IonContent` (bài học v1.10.0) — ĐÃ ĐÓNG SỔ ở
    v1.33.0**: ba file cuối (`SyncSettings`, `SettingsPage`, `PerfDebugModal`) đã đổi sang biến
    `--padding-*`; grep toàn `src/` nay sạch. **Luật giữ về sau: KHÔNG dùng `className="ion-padding"`
    trên `IonContent` — nó không có tác dụng; luôn set qua biến `--padding-*`.** **Nav chữ-bên-icon = won't-do
  (đóng sổ).** **v1.19.0 image-coupling ĐÃ GIẢI:** worker Prod v0.13.0 xử ảnh→PDF từ v0.12.0 → app
  nhận-ảnh lên Prod được. *Bản APK thực trên tablet Gú (Prod): huynh xác nhận đang ở version nào —
  doc không tự suy.*
  - **Gate S20 FE — ĐÃ ĐO 2026-07-28 (buổi đo trên máy Prod của Gú, app v1.35.0): PASS.**
    *Máy:* `RF8RA06HA9Z` **SM-G780G**, **RAM 7.44 GB**, **1080×2400 @480dpi**, kho Prod thật (107 PDF).
    *Cách đo:* CC chỉ-đọc, huynh thao tác máy; PSS = **tiến trình chính + renderer**, lấy mẫu 3s/lần.
    - **Mốc nền S20 FE-class** (trung vị): Home mới mở **185** · đọc đơn 61MB **401** ·
      split 61+20MB **456** · sau 1 lần đổi **456** · sau 10 lần đổi **436 MB**.
    - **Ca nặng nhất kho** (pane trên **214.5 MB** + pane dưới **61 MB**): **đỉnh 868.3 MB**;
      đổi sang 35MB còn 839. **Không crash, PID không đổi suốt 640s**, máy `status normal`
      (Free RAM 3.6 GB). Nhả-trước-nạp-sau vẫn đúng ở ca nặng: bấm "Đổi" nhả **68.9 MB**.
    - **10 lượt đổi: CHỮNG, không leo thang.** Plateau đầu 455.9 → cuối 435.6 = **−20.3 MB**
      (chỉ 3/7 lượt tăng). *Cạm bẫy đã vấp:* hồi quy thô trên cả pha ra +7.33 MB/phút trông như
      "leo đều" — do MỘT đỉnh nhọn kéo lên, **phải cắt theo từng lượt** mới đọc đúng.
    - *Đỉnh nhọn chưa giải thích được (ghi nguyên trạng):* một lượt vọt 709 MB trong ~15s rồi tự
      nhả 225 MB; tài liệu tra cứu lượt đó chỉ **0.3 MB** nên KHÔNG do nó. Nghi pane trên (giáo
      trình 398 trang) dồn raster khi cuộn nhanh — chưa đủ dữ kiện khẳng định.
  - **CHỖ VÊNH ĐÃ GỠ — gate cũ ghi "S20 FE-class (res cao + **6GB**)" là SAI tiền đề:** S20 FE của
    Gú là **bản 8GB** (đo được 7.44 GB). Vậy buổi này đóng được ô **"res cao + 8GB"**, KHÔNG phải ô
    "res cao + 6GB". Ô còn trống trên giấy: **1080×2400 + 6GB** — nhưng **rủi ro đã bị chặn bằng số**:
    gấp **2.25× số điểm ảnh** (720×1600 → 1080×2400) mà đỉnh chỉ tăng **829 → 868 MB (+4.7%)**, tức
    ~870 MB trên máy 6GB vẫn là ~14% RAM. **Và quan trọng hơn: mục đích của gate là bảo vệ Gú —
    máy Gú đang dùng CHÍNH LÀ máy vừa đo và nó PASS.** Đề xuất: đóng gate; nếu sau này có máy
    1080×2400 + 6GB thì đo bổ sung cho đủ ô, không phải để chặn ship.
  - **"Giữ lại sau phiên nặng" — ĐÃ GIẢI, KHÔNG PHẢI RÒ.** Hiện tượng: rời Viewer về Home vẫn cao
    hơn lúc mới mở (máy 6GB 200→336 = +135 MB; S20 FE **185→506 = +321 MB**). **Cách chứng minh
    (chỉ-đọc, bằng `dumpsys meminfo <pid renderer>` mục App Summary):**
    (1) **Java Heap 0.7 MB · Native Heap 0.8 MB · Graphics 0** → app KHÔNG ôm đối tượng;
    (2) **`TOTAL SWAP PSS` nhảy 3.1 MB (lúc split) → 231.3 MB (lúc về Home)** → OS đã nén/đẩy
    ~228 MB sang **zram** ngay khi rời Viewer, tức đang được thu hồi;
    (3) **RSS 238.6 MB < PSS 376.8 MB** → phần lớn PSS đang kế toán cả trang đã swap, KHÔNG nằm
    trong RAM vật lý; (4) máy `status normal`, free 3.98 GB → không có áp lực buộc trả thêm.
    → Con số "giữ lại" là **PSS kế toán**, RAM vật lý thực bị chiếm nhỏ hơn nhiều. *Phép thử tuyệt
    đối (chưa cần chạy):* ép áp lực bộ nhớ thật rồi đo lại — chỉ làm nếu sau này thấy máy Gú ì.
- **v1.49.0: câu hỏi luật ngày Tết ở màn Tìm (1/1/2027).** Nhánh `feat/tet-laws` rồi
  `release/1.49.0`. Mỗi ngày một câu lúc ô tìm trống, tới hết 20/2/2027; điều luật tìm trong chỉ mục
  theo nhãn và câu trích, chạm là mở đúng trang; theo công tắc "Trang trí dịp lễ".
  - **Verify:** vitest 656/656, JUnit 48/48, lint 0 lỗi, tsc. APK release 1.49.0 sha1 `fefe986…`
    (13 061 849 B, hơn 1.48.0 khoảng 3 KB, cất ở `releases/`) cài đè trên UBS1 + Redmi Note 9S:
    bảng "Có gì mới" hiện mục 1.49.0, chạm câu hỏi mở đúng trang trên **cả hai**. Bàn phím, công
    tắc, ra nền và quay lại kiểm ở bản build thử trước đó cùng ngày (sau đó chỉ đổi lời một câu).
    Mở màn Tìm trên UBS1, 3 lượt mỗi bản: 1.48.0 1,87 đến 1,96 s, bản thử 1,92 đến 1,97 s.
    Chưa thấy trên máy thật: 11 câu lao động và thương mại (kho QA không có hai luật này) và câu
    của các ngày khác.
    **e2e 10/10 · 4 ph 51 s · app v1.49.0 (UBS1).**
- **v1.48.0: theme Tết 2027 (1/1/2027).** Nhánh `feat/tet-theme` rồi `release/1.48.0`. Đồ Tết ở
  Trang chủ, Tìm, Thêm, Cài đặt từ 31/12/2026 tới hết 20/2/2027; công tắc "Trang trí dịp lễ" mặc
  định bật, tắt cả đồ trang trí lẫn clip lễ.
  - **Verify:** vitest 606/606, JUnit 48/48, lint 0 lỗi, tsc. APK release 1.48.0 sha1 `d04cd8b…`
    (13 058 389 B, hơn 1.47.0 khoảng 0,42 MB, cất ở `releases/`) cài đè trên UBS1 + Redmi Note 9S:
    clip Tết tự phát, đồ Tết đủ trên các màn, bảng "Có gì mới" hiện mục 1.48.0 trên **cả hai**.
    Tắt và bật công tắc rồi mở lạnh kiểm ở bản build thử trước đó cùng ngày (phần công tắc và clip
    không đổi từ đó). Đo liền nhau trên UBS1, 3 lượt mỗi bản, mở lạnh tới Trang chủ gồm clip:
    1.47.0 4,53 đến 4,55 s, 1.48.0 4,54 đến 4,59 s. Cuộn Trang chủ: 0,77% khung giật (1.47.0: 0,38
    đến 1,15%).
    **e2e 10/10 · 5 ph 1 s · app v1.48.0 (UBS1).**
- **v1.47.0: clip mở app dịp Tết 2027 (26/12).** Nhánh `feat/tet-clip` rồi `release/1.47.0`.
  `OpeningClip.TET` phát từ 31/12/2026 tới hết 20/2/2027 (panda xông đất); `forDate` nhận thêm năm
  vì Tết theo âm lịch. Riêng năm 2026 clip Noel dừng sau 30/12.
  - **Verify:** vitest 520/520, JUnit 44/44 (`OpeningClip` 9, `RendererLoss` 4), lint 0 lỗi, tsc.
    Hai máy test để ngày 26/12. APK release 1.47.0 sha1 `0a9eb17…` (12 637 511 B, hơn 1.46.0 khoảng
    1,75 MB, cất ở `releases/`; bản build đầu `7baa492` chưa có bản sửa dưới đây, đã thay, chưa từng
    lên máy Gú) cài đè trên UBS1 + Redmi Note 9S: clip Noel chạy và bảng "Có gì mới" hiện mục 1.47.0
    trên **cả hai** (UBS1 xem bảng ở bản build đầu, cùng câu chữ). Clip Tết **chưa phát trên máy**
    (chưa tới 31/12, không đổi ngày máy): kiểm bằng JUnit và xem thẳng file. Không đo lại thời gian
    mở app.
    **e2e 10/10 · 5 ph 6 s · app v1.47.0 (UBS1).**
  - **Sửa báo nhầm "Tài liệu quá nặng":** lộ ra khi nghiệm thu bản build đầu trên UBS1 (lần mở đầu
    báo nhầm và mất clip). Android dọn renderer lúc app ở nền, app bật cờ `viewer_crash` và dựng lại
    ngay, rồi lại bị dọn. Giờ mất ở nền thì im lặng, quay lại app mới dựng lại (`RendererLoss`).
    Kiểm trên UBS1 bằng `adb shell am crash <pid renderer>`: quay lại app, mở lạnh, share file vào
    sau khi mất ở nền, và mất khi đang trên màn (vẫn báo); Redmi kiểm ca quay lại app. Chưa kiểm với
    PDF nặng thật và chưa chờ Android tự dọn.
  - **Nguồn clip Tết:** Grok Imagine trong Grok chat, hai bước như clip Noel, huynh duyệt 26/12.
    Bước 1 (sửa ảnh, tải lên khung đầu clip mặc định, 720 × 1280), prompt soạn sẵn: "Edit this image
    and keep everything else exactly the same: the panda's pose, position, size and face, the wooden
    double doors, the floor, the lighting and the framing. Dress the panda for Vietnamese Lunar New
    Year (Tet): a traditional Vietnamese red ao dai for men, a long brocade tunic with a standing
    collar, gold trim and a subtle woven gold flower pattern; a traditional Vietnamese khan dong, a
    round ring-shaped turban of neatly wrapped red fabric with a thin gold edge, worn on top of its
    white curled judge's wig so the wig curls still show under it; a short branch of bright yellow
    Vietnamese apricot blossoms (hoa mai, five round petals) held in its raised paw near the door;
    the brown book under its other arm is replaced by a small stack of plain red lucky money
    envelopes with a thin gold border and nothing written on them. Keep the panda's face fully
    visible. Cute and cozy. Same glossy 3D toy style. No text, letters or characters anywhere.
    Vertical 9:16, 720 x 1280." Bước 2 (video từ ảnh chọn ở bước 1), prompt soạn sẵn: "Animate this
    image as a vertical 9:16 video, about 6 seconds. Start exactly from this image. Locked-off
    static camera outside the doorway: no zoom, no pan, no cuts, the camera never moves through the
    door. Keep the panda exactly as in the image: glossy 3D toy panda, red ring-shaped Vietnamese
    turban over its white curled judge's wig, long red ao dai with gold trim, branch of yellow
    apricot blossoms in one paw, a small stack of plain red envelopes under the other arm, pink
    cheeks. The panda waves the blossom branch once at the doors; golden sparkles and yellow petals
    swirl out of the branch. The two doors are solid rigid wooden leaves hinged on their outer
    edges: by magic, the left leaf swings inward to the left and the right leaf swings inward to the
    right, away from the camera, so a gap opens in the middle and widens. The doors never slide
    sideways, fold, bend, split, shrink or move toward the camera. When open, both leaves rest
    against the inside walls and the door frame stays visible at the edges. Inside is a cozy library
    decorated for Vietnamese Lunar New Year: tall bookshelves, a large yellow apricot blossom tree
    in a ceramic pot, round red silk lanterns hanging from the ceiling, a long wooden table with
    square banh chung rice cakes wrapped in green leaves, a whole watermelon and a small white
    ceramic goat figurine, bright spring morning sunlight through a tall arched window, warm golden
    light. The panda walks two steps through the middle gap, just past the threshold, turns around
    to face the camera, smiles and waves with the blossom branch while a few yellow petals drift
    down around it, then stands still for the last second. No text, no writing on the lanterns or
    envelopes, no firecrackers, no extra characters." Ra 704 × 1280, 24 hình/giây, 6,04 s, có tiếng
    (bỏ khi cắt), không có chữ. Cắt bằng `scripts/make-opening-video.sh <nguồn> tet` (tới 1,25 s tua
    1,6 lần, phần còn lại 1,4 lần, 4,20 s, 1,52 MB). Clip gốc KHÔNG commit.
  - **Để lại:** UBS1 ghi "Chưa thấy Atomman" lúc kiểm, Redmi "Đã đồng bộ"; chưa tìm nguyên nhân.
- **v1.46.0: clip mở app mùa Noel (1/11).** Nhánh `feat/noel-clip` rồi `release/1.46.0`.
  `OpeningClip.NOEL` phát từ 1/11 tới hết 31/12, nhân vật ông già Noel. Ban đầu định phát từ 1/12
  cho thành bất ngờ; huynh đổi ý cùng ngày vì Gú muốn có không khí Noel ngay sau Halloween, nên ghi
  chú cho Pé nói thẳng Noel tới sớm.
  - **Verify:** vitest 520/520, JUnit 37/37 (`OpeningClip` 6), lint 0 lỗi, tsc. Hai máy test để ngày
    1/11. APK release 1.46.0 sha1 `432988c…` (10 891 869 B, hơn 1.45.0 khoảng 2,35 MB, cất ở
    `releases/`; bản build đầu `6880c86` phát Noel từ 1/12, đã thay, chưa từng lên máy Gú) cài đè
    trên UBS1 + dGen1, mở bằng `monkey`: clip Noel chạy trên **cả hai**. Bảng "Có gì mới" hiện mục
    1.46.0 trên cả hai ở bản build đầu (cùng version nên bản sau không hiện lại); câu chữ mới kiểm
    trong Cài đặt > "Có gì mới" trên UBS1. Đo 3 lượt trên UBS1 (chạm icon ở launcher): Trang chủ
    đứng yên 4,54 · 4,57 · 4,58 s (trung vị 4,57 s, ngang 1.44.1 và 1.45.0); trong thân clip khoảng
    dài nhất không có khung mới 0,16 đến 0,18 s, cuối đoạn vẫy có khoảng 0,26 đến 0,28 s như các bản
    trước; PSS app giây 13 khoảng 100,8 MB.
    **e2e 10/10 · 5 ph 15 s · $0 · Haiku 5.5 (không gọi model) · app v1.46.0.**
  - **Nguồn clip Noel:** Grok Imagine trong Grok chat, hai bước như clip Halloween, đạt ngay lượt
    đầu, huynh duyệt 1/11. Bước 1 (sửa ảnh, tải lên khung đầu clip mặc định, 720 × 1280), prompt
    nguyên văn: "Edit this image and keep everything else exactly the same: the panda's pose,
    position, size and face, the wooden double doors, the floor, the lighting and the framing. Dress
    the panda for Christmas as a cute little Santa: a red Santa hat with white fur trim and a white
    pom-pom, worn on top of its white curled judge's wig so the wig curls still show under the hat;
    a red coat with white fur trim and a black belt with a gold buckle; a small golden jingle bell
    on a red ribbon held in its raised paw near the door; the brown book under its other arm is now
    wrapped as a present in red paper with a green ribbon bow. No beard: keep the panda's face fully
    visible. Cute and cozy. Same glossy 3D toy style. No text anywhere. Vertical 9:16, 720 x 1280."
    Bước 2 (video từ ảnh chọn ở bước 1), prompt nguyên văn: "Animate this image as a vertical 9:16
    video, about 6 seconds. Start exactly from this image. Locked-off static camera outside the
    doorway: no zoom, no pan, no cuts, the camera never moves through the door. Keep the panda
    exactly as in the image: glossy 3D toy panda, red Santa hat with white fur over its white curled
    judge's wig, red coat with white fur trim and a black belt, golden jingle bell in one paw, a
    present in red paper with a green bow under the other arm, pink cheeks, no beard. The panda
    rings the bell at the doors; golden sparkles and tiny snowflakes swirl out of the bell. The two
    doors are solid rigid wooden leaves hinged on their outer edges: by magic, the left leaf swings
    inward to the left and the right leaf swings inward to the right, away from the camera, so a gap
    opens in the middle and widens. The doors never slide sideways, fold, bend, split, shrink or
    move toward the camera. When open, both leaves rest against the inside walls and the door frame
    stays visible at the edges. Inside is a cozy library decorated for Christmas: tall bookshelves
    with green garlands and red ribbons, a tall Christmas tree with warm fairy lights and a gold
    star, small wrapped presents under the tree, a long reading table with candles, snow gently
    falling outside a tall arched window, warm golden light. The panda walks two steps through the
    middle gap, just past the threshold, turns around to face the camera, smiles and waves with the
    bell while a few snowflakes sparkle around it, then stands still for the last second. No text,
    no extra characters." Ra 720 × 1280, 24 hình/giây, 6,04 s, có tiếng (bỏ khi cắt), không có chữ.
    Cắt bằng `scripts/make-opening-video.sh <nguồn> noel` (1,5 · 1,45 · 1,4 lần, 4,20 s, 2,08 MB).
    Clip gốc KHÔNG commit.
  - **Để lại:** Tết chưa làm. Clip Halloween vẫn trong APK (tự phát lại từ 24/10 năm sau). Ở dGen1
    viên trạng thái đồng bộ ghi "Chưa thấy Atomman" lúc kiểm (UBS1 "Đã đồng bộ"); không liên quan
    bản này.
- **v1.45.0: clip mở app theo dịp lễ, bắt đầu với Halloween (26/10).** Nhánh `feat/holiday-clips`
  rồi `release/1.45.0`. `OpeningClip` (Java thuần) chọn clip theo ngày trên máy: từ 24 tới hết 31/10
  phát clip Halloween, ngày khác phát clip mặc định; hết lễ tự về clip mặc định, không cần bản cập
  nhật. Không có tuỳ chọn trong Cài đặt (giữ bất ngờ); công tắc "Hiệu ứng mở cửa" vẫn tắt mọi clip.
  Đã bác: ra một bản cho mỗi dịp, tuỳ chọn trong Cài đặt.
  - **Verify:** vitest 520/520, JUnit 35/35 (`OpeningClip` 4 mới), lint 0 lỗi, tsc. Hai máy test để
    ngày 26/10. APK release 1.45.0 sha1 `bad976c…` (8 544 739 B, hơn 1.44.1 khoảng 1,86 MB, cất ở
    `releases/`) cài đè trên UBS1 + dGen1, mở bằng `monkey`: clip Halloween chạy rồi bảng "Có gì
    mới" hiện đúng mục 1.45.0 trên **cả hai**; dGen1 không đứng hình (khoảng lâu nhất không có khung
    mới 0,05 s). Đo song song với 1.44.1 trên UBS1 (chạm icon ở launcher): Trang chủ đứng yên trung
    vị 4,58 s (4 lượt, lượt đầu 5,49 s vì máy vừa thức nên lớp video giữ khung cuối lâu hơn) so với
    4,56 s; trong clip không có lúc nào quá 0,2 s không có khung mới; PSS app giây 13 trung vị 102,2
    MB so với 104,1 MB.
    **e2e 10/10 · 4 ph 59 s · $0 · Haiku 5.5 (không gọi model) · app v1.45.0.** Số đo ở
    `Docs/perf/2026-10-24-opening-doors.md`, mục "Clip Halloween (1.45.0)".
  - **Nguồn clip Halloween:** Grok Imagine trong Grok chat (gói X Premium của huynh), hai bước,
    huynh duyệt clip 26/10. Bước 1 (sửa ảnh, tải lên khung đầu clip 1.44.1, 720 × 1280), prompt
    nguyên văn: "Edit this image and keep everything else exactly the same: the panda's pose,
    position, size and face, the wooden double doors, the floor, the lighting and the framing. Dress
    the panda for Halloween: a tall purple witch hat with an orange band, worn on top of its white
    curled judge's wig so the wig curls still show under the hat; a purple cape with small gold
    stars over its shoulders; a short wooden magic wand with a tiny glowing star tip held in its
    raised paw, pointing at the door; the brown book under its other arm becomes a spellbook with a
    small gold star on the cover. Cute and friendly, not scary. Same glossy 3D toy style. Vertical
    9:16, 720 x 1280." Bước 2 (video từ ảnh chọn ở bước 1), prompt nguyên văn: "Animate this image
    as a vertical 9:16 video, about 6 seconds. Start exactly from this image. Locked-off static
    camera outside the doorway: no zoom, no pan, no cuts, the camera never moves through the door.
    Keep the panda exactly as in the image: glossy 3D toy panda, purple witch hat with an orange
    band over its white curled judge's wig, purple cape with gold stars, magic wand in one paw,
    spellbook under the other arm, pink cheeks. The panda taps the doors once with the wand and
    golden sparkles burst from the wand tip. The two doors are solid rigid wooden leaves hinged on
    their outer edges: by magic, the left leaf swings inward to the left and the right leaf swings
    inward to the right, away from the camera, so a gap opens in the middle and widens. The doors
    never slide sideways, fold, bend, split, shrink or move toward the camera. When open, both
    leaves rest against the inside walls and the door frame stays visible at the edges. Inside is a
    cozy library decorated for Halloween, cute and not scary: tall bookshelves, a long reading table
    with glowing smiling jack-o'-lanterns, floating candles, a few small friendly bats near the
    ceiling, warm orange and purple light, a tall arched window. The panda walks two steps through
    the middle gap, just past the threshold, turns around to face the camera, smiles and waves the
    wand, leaving a small trail of sparkles, then stands still for the last second. No text, no
    extra characters." Ra 720 × 1280, 24 hình/giây, 6,04 s, có tiếng (bỏ khi cắt). Bìa sách có chữ
    dù prompt dặn không chữ. Cắt bằng `scripts/make-opening-video.sh <nguồn> halloween` (1,6 · 1,3 ·
    1,6 lần, 4,20 s, 1,65 MB). Clip gốc KHÔNG commit.
  - **Để lại:** Noel và Tết chưa làm (Tết ghi ngày dương lịch từng năm); mỗi clip lễ thêm khoảng 1,9
    MB vào APK. Các mục để lại của 1.44.0 vẫn còn.
- **v1.44.1: clip mở app làm lại bằng Grok Imagine (25/10).** Nhánh `release/1.44.1`. Cùng câu
  chuyện với 1.44.0 (panda đi tới, đẩy hai cánh cửa thư viện, bước vào, quay lại vẫy), tóc giả gọn
  hơn, hình nét hơn, cửa xoay vào trong trên bản lề. Code chạy clip không đổi; đổi clip, hai ảnh
  tĩnh (giờ 720 × 1280) và nhịp cắt trong `scripts/make-opening-video.sh` (1,7 · 1,35 · 1,45 lần,
  ra 4,17 s).
  - **Verify:** vitest 520/520, JUnit 31/31, lint 0 lỗi, tsc. Đo song song với 1.44.0 trên UBS1
    cùng buổi, cùng script (chạm icon ở launcher, 3 lượt mỗi bản; 1.44.0 cài lại bằng
    `adb install -r -d`): Trang chủ đứng yên trung vị 4,55 s so với 4,58 s; PSS app giây 13 trung
    vị 105,0 MB cả hai bản; trong clip không có lúc nào quá 0,2 s không có khung mới. APK release
    1.44.1 sha1 `75cb7e6…` (6 689 129 B, cất ở `releases/`) cài đè
    trên UBS1 + dGen1, mở bằng `monkey`: clip chạy rồi bảng "Có gì mới" hiện đúng mục 1.44.1 trên
    **cả hai**; dGen1 cắt vuông vẫn thấy cửa mở và panda vẫy.
    **e2e 10/10 · 5 ph 1 s · $0 · Haiku 5.5 (không gọi model) · app v1.44.1.** Số đo ở
    `Docs/perf/2026-10-24-opening-doors.md`, mục "Clip Grok (1.44.1)".
  - **Nguồn clip:** Grok Imagine trong Grok chat (gói X Premium 30 USD/tháng của huynh; API xAI
    tính tiền riêng nên không dùng). Ảnh bắt đầu: khung giây 1,05 của clip Higgsfield 1.44.0, cắt về
    720 × 1280. Ra 720 × 1280, 24 hình/giây, 6,04 s, có tiếng (bỏ khi cắt), không thấy watermark.
    Lượt 1 (prompt ngắn): 2 clip đều mở cửa sai, cánh trượt ngang như cửa lùa rồi teo thành mảnh
    gỗ. Lượt 2, prompt tả bản lề, 3 trên 3 clip đúng; huynh chọn clip 3. Prompt lượt 2 (nguyên văn):
    "Animate this image as a vertical 9:16 video, about 6 seconds. Start exactly from this image.
    Locked-off static camera outside the doorway: no zoom, no pan, no cuts, the camera never moves
    through the door. Keep the panda exactly as in the reference: glossy 3D toy panda, white curled
    judge's wig with a black band, pink cheeks, holding a small brown book. The panda puts both paws
    on the doors and pushes. The two doors are solid rigid wooden leaves hinged on their outer
    edges: the left leaf swings inward to the left and the right leaf swings inward to the right,
    away from the camera, so a gap opens in the middle and widens. The doors never slide sideways,
    fold, bend, split, shrink or move toward the camera. When open, both leaves rest against the
    inside walls and the door frame stays visible at the edges. Warm golden light from a cozy
    library with tall bookshelves, a long reading table and a tall arched window. The panda walks
    two steps through the middle gap, just past the threshold, turns around to face the camera,
    smiles and waves with one paw while holding the book, then stands still for the last second.
    No text, no extra characters." Clip gốc KHÔNG commit.
  - **Để lại:** như 1.44.0 (chưa kiểm "Xoá hiệu ứng động" trên máy, các Minor của review video).
- **v1.44.0: mở app bằng video panda mở cửa thư viện (24-25/10).** Spec
  `Docs/superpowers/specs/2026-10-25-mo-cua-video-design.md` (thay phần lớp cửa của
  `2026-10-24-mo-cua-tu-sach-design.md`), nhánh `feat/opening-doors` rồi `release/1.44.0`. Mỗi lần
  mở lạnh, clip 4,2 s (panda thẩm phán ôm sách đi tới, đẩy cửa thư viện, bước vào, quay lại vẫy)
  phát bằng lớp Android (`SurfaceView` + `MediaPlayer`) nằm trên WebView; chạm hoặc back để bỏ qua;
  công tắc "Hiệu ứng mở cửa" trong Cài đặt; không chạy khi quay lại từ nền, mở qua share, sau sự
  cố, khi máy xoá hiệu ứng động. Splash, nền cửa sổ, nền WebView và `index.html` cùng màu kem: hết
  khung trắng lúc mở app. Đã thử và bỏ trên cùng nhánh: cửa tủ vẽ bằng CSS (panda đứng chào rời
  rạc; WebView đứng 1,2 đến 1,9 s ngay sau khi Trang chủ vẽ lần đầu và chặn cả luồng giao diện của
  app, nên cửa phải chờ, Trang chủ chậm 1,9 s; bản video đầu dùng `TextureView` cũng đứng 1,3 s).
  - **Verify:** vitest 520/520, JUnit 31/31 (`OpeningGate` 7, `OpeningFlow` 14), lint 0 lỗi, tsc.
    Đo trên UBS1 (chạm icon ở launcher, 3 lượt, so với 1.43.1): Trang chủ hiện ở trung vị 5,14 s so
    với 4,45 s (+0,69 s, huynh chấp nhận, giữ nhịp 4,2 s và lần mờ 300 ms); clip không đứng hình;
    PSS app giây 13: 98,5 MB so với 99,4 MB (trước khi thả hai ảnh tĩnh là 106,4 MB). Kiểm tay trên
    UBS1: chạm và back bỏ qua, bấm Home giữa clip rồi mở lại không phát lại, share lúc app tắt và
    share giữa clip đều ra bảng chọn đích, tắt công tắc thì không có clip. dGen1: clip cắt vuông vẫn
    đủ đoạn, splash có huy hiệu panda. APK release 1.44.0 sha1 `b04e43e…` (6 640 717 B, sao lưu ở
    `android/app/build/acceptance-1.44.0/`) cài đè trên UBS1 + dGen1, mở bằng `monkey`: clip chạy rồi
    bảng "Có gì mới" hiện đúng mục 1.44.0 trên **cả hai**.
    **e2e 10/10 · 4 ph 58 s · $0 · Haiku 5.5 (không gọi model) · app v1.44.0.** Số đo đầy đủ ở
    `Docs/perf/2026-10-24-opening-doors.md`.
  - **Nguồn clip:** Higgsfield **Genjutsu** (lượt free, style mặc định, 720p), chuyển động lấy từ
    một clip tham chiếu dọc do huynh tự quay (không công bố), ra 696 × 1320, 24 hình/giây, 5,96 s,
    Gú duyệt 25/10. Ảnh tham chiếu: panda P1 (tách nền) và cặp cửa C4, sinh bằng OpenRouter
    `google/gemini-nano-banana-2.1` (prompt ở `scripts/opening-art/`, script
    `scripts/gen-opening-art.mjs`, ban đầu làm cho bản cửa CSS); ảnh thư viện sinh bằng
    `google/gemini-3.1-flash-image` (nano-banana lúc đó bị giới hạn lượt). Tổng chi OpenRouter cả
    beat 1,13 USD. Prompt Genjutsu: panda từ @image1, cửa @image2, thư viện @image3; đi vào từ trái,
    cúi chào, đẩy hai cánh cửa, máy đi theo vào thư viện, quay lại vẫy; không chữ. Cắt và nén bằng
    `scripts/make-opening-video.sh` (ffmpeg, cwebp); clip gốc KHÔNG commit. Lượt Genjutsu đầu
    (clip tham chiếu ngang) ra khổ ngang: Genjutsu cho ra khổ theo clip tham chiếu.
  - **Để lại:** chưa kiểm "Xoá hiệu ứng động" trên máy (cần đổi thang hiệu ứng hệ thống); Minor
    của review: xoay máy giữa clip, hai ảnh tĩnh giải mã trên luồng chính, lỗi đồng bộ trong
    `prepare()`, script video để sót file tạm, TalkBack vẫn với tới Trang chủ dưới lớp video, vài
    ca còn thiếu trong `OpeningFlowTest`. Trang chủ tự đứng hình 1,2 đến 1,9 s sau lần vẽ đầu: việc
    của chính Trang chủ, chưa tìm ra phần nặng.
- **v1.43.1: màn Tìm nhả chỉ mục khỏi RAM (21-24/10).** Spec
  `Docs/superpowers/specs/2026-10-21-nha-chi-muc-ram-design.md`. Code ở phiên Claude cloud (nhánh
  `fix/search-index-ram`, merge `185eefb`), kiểm máy ở phiên local 21-22/10. Rời màn Tìm quá 3 phút
  (mở kết quả sang Viewer cũng tính) thì nhả chỉ mục toàn kho, app vào nền thì nhả ngay; quay lại thì
  nạp lại dưới danh sách kết quả cũ, kèm dòng "đang cập nhật chỉ mục…". "Dựng lại chỉ mục" nay luôn
  làm lần vào Tìm kế tiếp dựng lại. Câu gợi ý khi không ra kết quả đổi em dash thành dấu hai chấm.
  - **Verify:** vitest 502/502, lint 0 lỗi, tsc. Bản nhánh (APK `4509809`, trước bump) đo PSS so với
    1.43.0 trên UBS1 + dGen1 (tiến trình chính + renderer đúng UID): ở nền sau Viewer 60 s 296 → 208
    MB (UBS1), 362 → 269 MB (dGen1); lần đầu vào Tìm rồi chuyển app, 4 phút ở nền 260 → 166 MB (UBS1,
    bản cũ còn 122 MB nằm ở zram). Tiền cảnh không có áp lực thì chưa giảm (V8 chưa thu gom), ép
    `RUNNING_CRITICAL` thì 299 → 210 MB. Ionic bắn leave/enter thật (quay màn), `pause` nhả, "Dựng
    lại" hai lần đều từ 0, câu gợi ý đúng trên cả hai máy. Quay lại Tìm sau khi đã nhả: WebView bận
    khoảng 1 s, "đang cập nhật" tắt sau 3,3 s (UBS1) và 4,4 s (dGen1). APK release 1.43.1 sha1
    `7502667…` (sao lưu ở `android/app/build/acceptance-1.43.1/`) cài đè trên UBS1 + dGen1, mở bằng
    `monkey`: bảng "Có gì mới" hiện đúng mục 1.43.1 trên **cả hai**.
    **e2e 10/10 · 4 ph 9 s · $0 · Haiku 5.5 (không gọi model) · app v1.43.1.** Huynh duyệt ghi chú
    cho Pé 24/10.
  - **Để lại:** hai Minor của review (test trang "quay lại trong 3 phút" trả đồng hồ thật trước
    `enter`; chưa có test trang khoá việc giữ danh sách cũ trong 130 ms chờ gõ); toast "Đã xoá chỉ
    mục" ở Cài đặt còn em dash. Kho QA thêm môn "Hình sự" (23/10, xếp đầu) đẩy hàng "Luật Công Chứng"
    của bộ chọn xuống dưới thanh tab trên UBS1, lượt e2e đầu 9/10; test Mục lục chia đôi nay kéo từng
    hàng lên khỏi thanh tab trước khi chạm (`0b3bbd1`).
- **v1.43.0: Mục lục Điều trong Viewer (21/10).** Bậc 1 của spec §8, spec
  `Docs/superpowers/specs/2026-10-21-muc-luc-dieu-design.md`. Code ở phiên Claude cloud (nhánh
  `feat/muc-luc-dieu`, merge `6fa7e58`), kiểm máy ở phiên local cùng ngày. Bảng Chương/Điều lấy từ
  sidecar, đọc sau khi trang đầu vẽ xong; nút ≡ cạnh 🔍 ở footer, chữ "Mục lục" trên vạch chia cho
  pane dưới; lọc theo số (khớp đúng trước, ô lọc ghim ở đầu sheet), đánh dấu và tự cuộn tới Điều đang
  đọc, chạm để nhảy. Tài liệu không có Điều thì không có nút.
  - **Verify:** vitest 470/470, lint 0 lỗi, tsc. APK release 1.43.0 sha1 `d8b7b7d…` (sao lưu ở
    `android/app/build/acceptance-1.43.0/`) cài đè trên UBS1 + dGen1, mở bằng `monkey`: bảng "Có gì
    mới" hiện đúng mục 1.43.0 trên **cả hai**. dGen1 với APK này: Luật DN 2020 ở tr. 60 có nút, lọc
    "45" ra "1 Điều khớp", chạm thì tới tr. 23. Kiểm tay đủ checklist trên APK của nhánh (trước
    bump): tên Điều, hai Điều 3 (tr. 1 và 128), lọc "3" ra 3 rồi 30 đến 39, dấu "đang đọc", split
    (chữ chỉ hiện sau khi pane dưới vẽ, "Đổi" thì mất ngay, pane trên đứng yên), footer 720 × 720.
    Đo trên dGen1 (quay màn): nút hiện chậm hơn trang đầu dưới 0,16 s với bộ luật (BLDS 689 Điều,
    sidecar 0,87 MB), dưới 0,85 s với sidecar nặng nhất kho (8,65 MB); `openDoc` BLDS 1,46 s so với
    1,55 s ở 1.42.4; cuộn ngay sau khi mở sidecar 8,65 MB giật 6,4 đến 8,8% so với 6,5 đến 11% ở
    1.42.4 (`gfxinfo`); cuộn sheet 689 hàng 0,95% giật. Kho QA (182 sidecar, chạy đúng `buildToc`):
    72 tài liệu có `dieu`, 4.646 Điều, 0 ca "Điều 8Tên" hay "Điều 5 - Tên". Cả hai máy vẫn 20 file
    `_reading`, không bản "(1)".
    **e2e 8/8 · 3 ph 17 s · $0 · Haiku 5.5 (không gọi model) · app v1.43.0.** Huynh duyệt câu chữ
    trên màn và ghi chú cho Pé 21/10. Prod từ 2026-10-21 (đi thẳng từ 1.42.3).
  - **Để lại:** 8 tài liệu hội thảo (`Hình sự chung/Tài liệu tham khảo`) có Điều do worker bắt từ
    đoạn trích, nên vẫn có nút với vài Điều rời; trên màn 360 dp (UBS1) chữ gợi ý "Tới trang…" bị
    cắt khi có nút ≡ và tổng trang 3 chữ số; bốn Minor của review ghi ở CHANGELOG 1.43.0.
- **v1.42.4: dọn nốt review của bản kho bị giấu (20-21/10).** Không spec/plan, chi tiết ở
  CHANGELOG 1.42.4. Nhập lô dừng vì kho bị giấu thì báo số file đã vào và tên file cần gửi lại; lưu
  tiến độ chỉ coi là đã lưu khi lưu xong, lỗi thì chờ 2 s rồi thử lại; `createDir` không xoá được
  bản trùng thì nói tên folder còn sót; "Dựng lại chỉ mục" kiểm kho bằng một lần liệt kê gốc;
  `KHO_HIDDEN` đổi một lần ở `src/plugins/saf.ts`; lỗi lưu tiến độ ra logcat bản release qua
  `SafPlugin.logWarn` (tag `GuApp`, không bật `loggingBehavior`).
  - **Verify:** vitest 423/423, lint 0 lỗi, tsc trên nhánh `release/1.42.4`; JUnit 10/10 (9
    `SafNamesTest`) ở `945f93b`, nhánh release không đổi native. APK release 1.42.4 sha1 `b5c64d9…`
    (sao lưu ở `android/app/build/acceptance-1.42.4/`) cài đè 1.42.3 trên UBS1 + dGen1, mở bằng
    `monkey`: bảng "Có gì mới" hiện đúng mục 1.42.4 trên **cả hai**. dGen1: "Đọc tiếp" rồi cuộn,
    `_reading-<id>.json` ghi trang 25 tại chỗ (JSON hợp lệ); cả hai máy vẫn 20 file `_reading`, không
    bản "(1)". Bản dò cho `recordProgress` luôn ném lỗi (20/10, nhánh `fix/review-leftovers`): UBS1 ra
    `W/GuApp recordProgress failed`, cuộn 8 s thì 4 lần thử cách nhau khoảng 2,2 s.
    **e2e 8/8 · 3 ph 21 s · $0 · Haiku 5.5 (không gọi model) · app v1.42.4.** Huynh duyệt ghi chú
    cho Pé 21/10.
  - **Chưa kiểm chứng:** nhập lô dừng giữa chừng (phải nhập file thật vào kho QA), nhánh `createDir`
    không xoá được bản trùng, trạng thái provider giấu kho. dGen1 mở Viewer ở cỡ chữ rộng hơn khung
    (cắt phải), thấy từ 20/10 với cả bản `main`, chưa rõ vì sao.
- **v1.42.3: kho bị Android giấu thì báo khởi động lại máy, không chia đôi folder (17-18/10).**
  Sửa lỗ phát hiện ở Judexp (lấy plugin SAF từ app này; Judexp `feb0f94` native, `5d252cd` JS),
  không spec/plan. dGen1 17/10 sau một lần boot lỗi: `com.android.externalstorage` không thấy
  `/storage/emulated` nên coi cả kho là ẩn (logcat `Queried directory "primary:Download/..." is
  hidden`), mọi folder liệt kê rỗng nhưng tạo folder vẫn được → `ensureDir` ra `_inbox (1)`. Nay
  `ensureDir`/`createDir`/`writeFile`/`copyToDir` thấy provider trả `tên (k)` (hoặc không cho biết
  tên) mà danh sách đọc tươi không có `tên` thì xóa bản trùng rỗng, trả `KHO_HIDDEN`; JS
  (`src/storage/khoHidden.ts`) báo "Khởi động lại máy rồi mở lại app" ở Trang chủ, "Đi in", Nhập
  file, "Dựng lại chỉ mục", không ghi gì, giữ chỉ mục tìm kiếm. Kèm: "Thư mục mới" = `slide` cạnh
  `Slide` trên đĩa không phân biệt hoa thường không còn ra `slide (1)`.
  - **Verify:** vitest 392/392, JUnit `SafNamesTest` 7/7, lint 0 lỗi, tsc. Fake SAF
    (`src/test/fakeSaf.ts`) có cờ `hideAll` / `rejectHidden` / `caseInsensitive`. APK release 1.42.3
    sha1 `b909450…` cài UBS1 + dGen1, mở bằng `monkey`: bảng "Có gì mới" hiện trên **cả hai** (UBS1
    lần này có thấy). dGen1: lật trang, `_reading-<id>.json` ghi tại chỗ (JSON hợp lệ, vẫn 20 file
    `_reading`). UBS1 (code native y hệt, build trước bump): "Thư mục mới" = `slide` cạnh `Slide` →
    logcat `createDir req='slide' got='slide (1)'`, bản trùng bị xóa, sheet báo "Đã tồn tại", tài
    liệu không bị chuyển. Quét kho hai máy (`find`, cả `.stversions`): không folder "(k)" nào; 24 file
    tài liệu tên "(1)" đều từ tháng 7 và 04/10, không do bản này.
    **e2e 8/8 · 3 ph 18 s · $0 · Haiku 5.5 (không gọi model) · app v1.42.3.** Prod từ 2026-10-20.
  - **Chưa kiểm chứng:** trạng thái provider giấu kho (không tái hiện được, dGen1 khỏi sau khi khởi
    động lại); dùng lại `_Inbox` khác hoa thường và `writeFile` gặp file khác hoa thường (kho QA không
    có tên như vậy). Review `/code-review` 15 phát hiện, sửa 8; 7 còn mở ghi ở CHANGELOG 1.42.3.
  - **Bẫy thiết bị:** sau khi khởi động lại, đồng hồ UBS1 có thể về **24/09/2024** (`auto_time=1`
    nhưng chưa có mạng) → tiến độ đọc mang mốc 2024 thua bản ghi 2026, 4 test e2e chờ "Đọc tiếp
    <tài liệu>" đỏ (4/8). Đỏ ở các test đọc thì xem `adb shell date` trước. Đĩa kho của UBS1 **không
    phân biệt** hoa thường, của dGen1 **có phân biệt** (thử "slide"/"Slide" chỉ trên UBS1).
- **v1.42.2: tra "điều 3" ra đúng Điều 3 trước (16/10).** Sửa lỗi Gú báo (Luật Thương mại 2005),
  không spec/plan. Chữ cuối câu tra luôn khớp tiền tố, nên "3" khớp cả 34, 312; xếp theo vị trí rồi
  độ dài thì Điều 3 (kèm đoạn mở đầu) thua các Điều 3x chỉ có tiêu đề. Nay hai bậc: chữ cuối khớp
  NGUYÊN từ trước, khớp tiền tố sau (`eachMatch` báo `whole`; `search` và thẻ `searchDocs` cùng thứ
  tự, nên thẻ vẫn = dòng đầu sheet). Không đổi chỉ mục, không đổi số đoạn khớp.
  - **Verify:** tái hiện trên sidecar thật Luật DN 2020 (kéo từ UBS1, chỉ đọc) bằng harness tạm gọi
    `indexDoc`/`mergeShards`/`search`: "điều 3" 18 đoạn, "Điều 3. Áp dụng Luật Doanh nghiệp…" đứng
    **#11** trước sửa, **#2** sau sửa (#1 là "Điều 3. Điều khoản chuyển tiếp" tr.128 của luật sửa
    đổi, ngắn hơn). UBS1, APK release 1.42.2 sha1 `98beac5…`: sheet "Tìm trong tài liệu này" gõ
    "dieu 3" → 18 đoạn, hai Điều 3 ở #1–#2, rồi đoạn dẫn chiếu "Điều 3", Điều 3x sau cùng.
    **e2e 8/8 · 3 ph 18 s · $0 · Haiku 5.5 (không gọi model) · app v1.42.2.** dGen1 (cùng APK, cài
    đè 1.42.1, mở bằng `monkey`): bảng "Có gì mới" tự hiện đúng một mục 1.42.2, WebView không đen;
    màn Tìm "dieu 3" thẻ đầu (BLHS 2015) là "Điều 3. Nguyên tắc xử lý" (1.42.1 ngay trước khi cài:
    "Điều 35. Phạt tiền"), vẫn 2.557 đoạn / 94 tài liệu; sheet Luật DN 2020 18 đoạn, thứ tự trang
    128 · 1 · 128 · 128 · 122 rồi mới tới Điều 3x (16–21), y như harness; bấm "Điều 3 · trang 1" →
    "Trang 1 / 129" (vị trí đọc Luật DN 2020 trong kho QA vì thế giờ là trang 1).
  - **Bẫy kiểm tay (UBS1):** gõ chữ "u" bằng `adb shell input text`/`keyevent` đều bị Gboard nuốt
    (đã ghi ở `e2e/README.md`), máy không có lệnh clipboard qua adb → chạm phím "u" trên bàn phím ảo
    bằng toạ độ. Phím ESC (`keyevent 111`) để cất bàn phím ĐÓNG luôn sheet; cất bằng cách chạm tiêu đề.
  - **UBS1 không thấy bảng "Có gì mới":** cài 1.42.2 rồi mở lần đầu bằng `agent-device open` thì không
    thấy bảng (mở lại bằng `monkey` cũng không, tức lần đầu đã ghi là đã xem). dGen1 mở bằng `monkey`
    thì bảng hiện đúng → tính năng chạy; nghi lần mở qua agent-device đã đóng bảng, chưa chứng minh.
    Kiểm tay bảng sau khi cài: mở lần đầu bằng `monkey`, không qua agent-device.
- **v1.42.1: slide cuộn tới cuối là đọc xong · "Có gì mới" gọn hơn (14/10).** Beat polish, không spec/plan
  (thiết kế ngắn huynh duyệt trong phiên). (a) **Cuộn tay tới cuối slide dừng "7 / 8"**: ở đáy hai
  slide cuối hiện trọn, luật "trang chiếm nhiều màn nhất" (1.41.1) chọn trang trên khi bằng nhau →
  slide đọc xong không bao giờ rời "Đang đọc dở". Nay chạm đáy = trang cuối (`pageInView`, cần
  `maxTop > 1` nên tài liệu vừa khung/dư 1 px không bị tính xong khi mở); trang vừa nhảy vẫn giữ tới
  khi kéo. (b) Nhãn Mới/Sửa lỗi/Cải thiện cùng bề rộng (`6.4em`) → cột chữ ghi chú thẳng. (c) Cài
  đặt → "Có gì mới" thành thẻ như các mục khác (`SettingsRow` dùng chung), version một nguồn
  `__APP_VERSION__`. (d) e2e bấm "Đã hiểu" tới khi hết.
  - **Review (Opus) bắt 1 Important, đã sửa:** cú kéo chỉ NHẢ trang đang giữ, không đọc lại màn
    hình; ở đáy kéo không cuộn → không có sự kiện scroll → deck 1.42.0 để lại ở "7 / 8" mở lại nằm
    sẵn ở đáy, vuốt mãi vẫn 7 / 8 (tái hiện trên UBS1 với APK đầu `ce04947`). Nay `release()` báo có
    giữ hay không, kéo một ngón nhả trang giữ → `recompute` một lần. Kèm: ngưỡng `maxTop > 1`.
  - **Verify:** tái hiện lỗi trên 1.42.0 trước khi sửa (UBS1, "0. GIỚI THIỆU MÔN HỌC": cuộn lên 5 / 8,
    xuống đáy 7 / 8). APK release cuối 1.42.1 sha1 `fd1f95a…`. UBS1: cuộn tay tới đáy: **8 / 8**,
    thanh tiến độ đầy, deck rời "Đang đọc dở"; tạo trạng thái kẹt (nhảy 7 → "Trang 7 / 8" ở Trang
    chủ) → mở lại từ thẻ → vuốt một lần ở đáy: **8 / 8**, deck rời danh sách. dGen1: bảng tự hiện
    đúng một mục 1.42.1, cột chữ thẳng; Cài đặt: thẻ "Có gì mới · Phiên bản 1.42.1" → 3 bản; cuối
    slide **8 / 8** (cỡ chữ Lớn); trạng thái đọc xong từ UBS1 sang qua Syncthing. e2e UBS1 (APK đầu
    `ce04947`): lượt NGAY sau cài (gặp bảng, `toTab` bấm "Đã hiểu") **8/8 · 3 ph 31 s**, lượt hai
    **8/8 · 3 ph 20 s**; APK cuối `fd1f95a`: **e2e 8/8 · 3 ph 18 s · $0 · Haiku 5.5 (không gọi model) · app v1.42.1**.
  - **Bẫy kiểm tay:** `agent-device click @ref` lên nút "Nhảy" khi bàn phím đang mở KHÔNG ăn (ô vẫn
    ghi số, trang không đổi) → chạm bằng toạ độ (`adb shell input tap`), như e2e làm. Trên dGen1
    `click @ref` vào nút môn cũng không mở → chạm toạ độ lấy từ `snapshot --json`.
  - **Để lại (review Minor #5, có từ trước):** tài liệu nhiều trang vừa trọn một khung không bao giờ
    được tính đọc xong, trong khi tài liệu 1 trang thì xong ngay khi mở.
- **v1.42.0 — "Có gì mới" ngay trong app (11/10).** Spec `Docs/superpowers/specs/2026-10-11-v1.42.0-whats-new-design.md`,
  plan cùng ngày. Lần đầu mở app sau cập nhật: bảng tự hiện các bản Pé chưa xem (tối đa 3, mới nhất
  trước); Cài đặt → "Có gì mới · Phiên bản X" xem lại 3 bản gần nhất. Ghi chú viết tay giọng huynh
  nhắn Pé (`src/whatsNew/notes.ts`), test chốt chống quên. Preferences `whats_new_seen`.
  - **Review toàn nhánh (Opus) + kiểm trên máy bắt 2 lỗi, đã sửa trước phát hành:** (1) bấm "Đã
    hiểu"/"Đóng" GỠ `IonModal` đang mở → Ionic bỏ bước dismiss → `aria-hidden` treo trên
    `ion-router-outlet`, Trang chủ biến khỏi cây trợ năng (UBS1: không thấy nút môn 10 s; lượt e2e đầu
    sau cài đỏ) → giữ bảng mounted, đóng qua `isOpen`, ghi đã xem đúng 1 lần; (2) vùng cuộn lồng trong
    `IonContent` phá chốt "không vuốt đóng khi đang cuộn" → để `IonContent` tự cuộn. 4 Minor để lại.
  - **Verify:** APK release 1.42.0 sha1 `c9644dd…` (CN=Gu Library). dGen1 — cài đè 1.41.1: bảng hiện
    đúng một mục 1.42.0 (máy chưa từng xem), nút back đóng gọn, tiến trình mới không hiện lại; Cài
    đặt → 3 bản, cuộn được, kéo ngược chỉ cuộn không đóng (sau sửa). UBS1 — APK tạm 1.42.2 (bản sửa +
    ghi chú tạm, không commit) cài rồi chạy e2e NGAY: bảng hiện, `toTab` bấm "Đã hiểu", nút môn thấy
    sau 0,96 s, **8/8**; APK thật: **e2e 8/8 · 3 ph 19 s · $0 · Haiku 5.5 (không gọi model) · app v1.42.0**.
  - **Bẫy:** Play Store tự cập nhật Android System WebView giữa lượt e2e → hệ thống giết app
    (`stop com.google.android.webview due to installPackageLI`) — lỗi hạ tầng, chạy lại. Muốn bảng tự
    hiện lại trên máy test đã xem: cài APK tạm có phiên bản cao hơn + một mục ghi chú tạm.
- **v1.41.1 — đọc tiếp không còn trôi trang (slide) · trợ năng · lỗi nhỏ của 1.41.0 (09–10/10).**
  Spec `Docs/superpowers/specs/2026-10-09-v1.41.1-page-drift-a11y-design.md`, plan cùng tên ngày 10/10.
  - **Lỗi chính (lộ ra từ e2e 08/10):** slide có trang thấp hơn nửa khung nhìn trôi +1 trang mỗi vòng
    rời đi/đọc tiếp (UBS1: 3 → 4 → 5 → 6). Gốc: `PdfView` cuộn MÉP TRÊN trang p lên đầu khung nhưng
    lấy trang ở GIỮA khung làm trang hiện tại và lưu nó. Sửa: `src/viewer/currentPage.ts` —
    `mostVisiblePage` (trang chiếm nhiều điểm ảnh nhất, bằng nhau → trang trên; trang cao bằng nhau
    thì trùng luật điểm giữa) + `pageHold` (cú nhảy giữ trang tới khi NGƯỜI DÙNG kéo > 8 px hoặc zoom).
  - **Lỗi thứ hai lộ ra lúc kiểm trên máy (đã sửa trước khi phát hành):** gõ số vào "Tới trang" rồi
    bấm "Nhảy" khi bàn phím còn mở → nhảy tới trang cuối ra "7 / 8": cú nhảy rơi vào khung thấp, bàn
    phím đóng, trình duyệt chặn cuộn ở đáy, bản pin đầu (so `scrollTop` ±1 px) buông. Nay pin chỉ
    buông khi người dùng kéo/zoom. *Lưu ý thiết kế có sẵn:* trang cuối = đọc xong → `recordProgress`
    bỏ tài liệu khỏi "Đang đọc dở".
  - **Khác:** thẻ màn Tìm hiện tên đã đổi (`displayNameMap`, theo cả `khoChanged` khi đổi tên lúc
    tab Tìm đang mở — review bắt); nhãn thẻ có "(môn …)"; dán ≥ 256 chữ khác nhau hết ra rỗng
    (`Uint16Array`); avgdl bỏ tài liệu 0 đơn vị (từng đảo thứ tự 2 thẻ); a11y: `DocPicker` thành nút
    có nhãn, `separator` dời xuống tay-nắm (nút "Tìm"/"Đổi" hết bị giấu), thẻ "Đang đọc dở" là nút
    "Đọc tiếp X, trang k / T". Không đổi chỉ mục, không đổi dữ liệu đọc dở.
  - **Review toàn nhánh (Opus):** "with fixes" — 1 Important (tên đổi không cập nhật trong cùng
    phiên) đã sửa; 6 Minor để lại (ledger), gồm: cuộn tay tới cuối slide chân trang dừng ở "7 / 8"
    (có từ trước); spec §6 nói "duyệt 1–4 trang" nhưng vòng lặp chạy từ trang 1 (hiệu năng ổn).
  - **Verify (APK release `Gu-Library-1.41.1-release.apk` sha1 `9d27bf4…`, cùng khoá CN=Gu Library):**
    UBS1 — test slide ĐỎ với `PdfView` cũ (vòng 1 ra trang 4) / XANH bản thật; nhảy trang cuối khi
    bàn phím mở ĐỎ bản pin đầu / XANH bản cuối; phóng to 2× (pinch qua `agent-device gesture pinch`)
    → rời → đọc tiếp đúng trang 3/57; kéo tay nhả pin, chân trang theo trang chiếm màn hình; thẻ Tìm
    hiện "Ôn tập thi cuối kì" (tên đổi). dGen1 (`install -r`, mở bằng launcher, không force-stop) —
    thẻ "Đọc tiếp" bấm được, bộ chọn trông như cũ, thanh chia lộ "Tìm"/"Đổi", Đổi → bộ chọn quay lại,
    thoát chia đôi giữ "Trang 4 / 57"; renderer sống. App 314/314 test.
    **e2e 8/8 · 3 ph 14 s (lạnh) / 3 ph 12 s (cache) · $0 · Haiku 5.5 (không gọi model) · app v1.41.1.**
  - **Bẫy mới:** `./gradlew assembleRelease` XOÁ SẠCH `android/app/build/outputs/apk/release/` (APK
    1.41.0 sha1 `dbc25c5` mất — dựng lại từ tag `v1.41.0` nếu cần). `agent-device open --foreground`
    (không `--relaunch`) lái được dGen1 mà không force-stop; trên màn vuông, phần tử nằm dưới thanh
    tab bị chạm trúng tab (đã gặp: "Mở thư mục VBPL" → tab Thêm).
- **Bộ test e2e (07–08/10, nhánh `feat/e2e-smoke-suite`): test khói trên máy thật, KHÔNG đụng app.**
  Thư mục `e2e/` riêng (tester-army/e2e 0.18.0 + agent-device, Haiku 5.5 qua OpenRouter từ 08/10,
  trước đó 4.5; key chỉ ở `~/.bash_profile`). Lệnh: `npm run e2e` (preflight → 10 test từ 1.43.0:
  tìm kiếm ×4, đọc tiếp ×3, chia đôi, Mục lục Điều ×2; 8 test từ 1.41.1 tới 1.42.4). Hướng dẫn + bẫy:
  `e2e/README.md`.
  - **Số (UBS1, app v1.41.0):** lần đầu chưa có cache 6/6 · 3 ph 14 s · $0,036 · lần chạy có cache
    (Task 5) 6/6 · 1 ph 44 s · $0,0034 · lượt cuối (Task 9) 6/6 · 1 ph 45 s · $0,0036 · **sau sửa
    review (08/10) 6/6 · 2 ph 8 s · $0,0034** (chân trang giờ chờ ổn định ~2,5 s). Test "tài liệu
    đang mở ở tab khác" đã được chứng minh bắt được lỗi v1.41.0: APK tạm bỏ bản sửa
    `useIonViewWillEnter` → test đỏ (bản test cũ vẫn xanh = rỗng), APK thật → xanh.
  - **Chỉ UBS1.** dGen1 0/6: engine force-stop app mỗi test → màn đen WebView (bẫy v1.38.0 verify,
    reboot mới hết). `openrouter/free` không chạy nổi agent (lỗi nhà cung cấp/giới hạn lượt).
    **Thử lại 08/10 tối từ dGen1 vừa reboot (Haiku): vẫn đỏ** — chỉ MỘT force-stop của `app.open()`
    ở test đầu là renderer bị từ chối (`process is bad`) → màn đen; `adb install -r` không gỡ được,
    reboot mới gỡ. Chạy được trên dGen1 phải bỏ relaunch (mất "mỗi test bắt đầu sạch") → giữ chỉ
    UBS1. Chi tiết + cách gỡ: `e2e/README.md` mục "Máy hỗ trợ".
  - **Beat dọn sau review (08/10 tối, nhánh `chore/e2e-cleanup`):** preflight phân biệt thiếu adb với
    không thấy máy; thông báo hết thẻ nói đúng lý do (không kết quả / thẻ 1 đoạn / nhãn trùng);
    `toTab` bấm back tới khi hết (tối đa 12); mọi `search()` chờ dựng chỉ mục; agent `default` mang
    luật chỉ-đọc như `explorer`; sửa câu chữ + số lệch trong README/perf doc; unit dùng serial giả;
    test chia đôi kiểm bằng locator rằng bộ chọn đã biến mất sau bước `act`. Verify UBS1 app 1.41.0:
    **e2e 6/6 · 2 ph 12–15 s · $0,0034 · Haiku 4.5** (có cache, 2 lượt). Lượt lạnh 5/6: trượt ở bước chọn tài
    liệu của test chia đôi — lỗi có sẵn, không do beat này (6 lượt lạnh riêng test đó: có/không luật
    chỉ-đọc đều 1/3 đạt). **Đổi model mặc định sang Haiku 5.5** (`anthropic/claude-haiku-5.5`, rẻ ~10×):
    UBS1 có cache **e2e 6/6 · 2 ph 8 s · $0,0003 · Haiku 5.5 · app v1.41.0**. Lượt lạnh 5.5: 4/6 — test
    đọc tiếp đỏ vì lỗi trôi trang slide (dưới), test chia đôi lộ cuộc đua đọc thẻ "Đang đọc dở" trước
    khi nó nạp (đã sửa) và agent 5.5 cũng nhầm môn là tài liệu (chốt locator bắt được).
  - **Khám phá (`npm --prefix e2e run explore -- "<đề>"`, chỉ-đọc + dấu vân tay kho):** thử 08/10
    trên v1.41.0 — kho không đổi 3/3 lượt, ~$0,4/đề, nhưng phát hiện duy nhất là báo nhầm → **cổng
    không đạt, CHƯA vào quy trình**; giữ để dùng tay. Chi tiết: `Docs/perf/2026-10-07-spike-e2e-agent-test.md`.
  - **Lỗi app lộ ra — ĐÃ SỬA ở 1.41.1 (cả mục này và mục slide dưới):** thanh chia đôi là `role="separator"` → nút "Tìm"/"Đổi"
    trên thanh không có trong cây trợ năng (trình đọc màn hình cũng không tới được); cùng một file
    nằm ở hai môn cho hai nhãn "Xem cả" giống hệt; thẻ "Đang đọc dở" không có role/nhãn; dòng của
    bộ chọn tài liệu khi chia đôi (`DocPicker`) là `div onClick` không role/nhãn → agent không phân
    biệt môn / thư mục / tài liệu (bước chọn tài liệu chạy lạnh chỉ ~1/3 đạt, 08/10).
  - **LỖI THẬT (ảnh hưởng Gú) — slide trôi trang khi đọc tiếp (lộ ra 08/10, ĐÃ SỬA ở 1.41.1).** Tài liệu có
    trang thấp cỡ nửa khung nhìn (slide 4:3 trên UBS1, vd "Hình sự chung / Slide / 0. GIỚI THIỆU MÔN
    HỌC"): mỗi vòng rời đi → "Đang đọc dở" mở lại **trôi thêm một trang** (3 → 4 → 5 → 6, tái hiện
    bằng locator). Gốc: `PdfView` `goToPage(p)` đặt mép trên trang p ở đầu khung nhìn, còn
    `recompute()` lấy trang ở GIỮA khung nhìn làm trang hiện tại và lưu nó. Ứng viên beat app kế.
- **v1.41.0 — màn Tìm gom kết quả theo tài liệu (06/10).** Đo "món xếp hạng chờ khi gặp" của
  v1.40.1 ra lỗi thật: `search()` gom tối đa 600 ứng viên (quét 2500) **theo thứ tự kho** rồi mới
  xếp → từ phổ biến chỉ ra môn đứng đầu A→Z (kho QA: "Hình sự chung" = 63% số đoạn). 17/30 câu
  chạm trần, 12 câu lệch nặng: "dieu tra" không tới BLTTHS, "hop dong" không tới
  Hop_dong_Chuong_1_2_4 lẫn BLDS 2015. Số đo + cách đo: `Docs/perf/2026-10-06-search-lech-thu-tu-kho.md`.
  - **Lõi:** mỗi đơn vị chỉ mục mang `n` = token bỏ dấu nối bằng một dấu cách (`" hop dong …"`) →
    kiểm cụm = `n.includes(" a b")`, ~50× rẻ hơn tách từ từng đoạn → **gỡ `CANDIDATE_CAP`,
    `SCAN_CAP`, `phraseAt`**, đếm chính xác. `SCHEMA` 3 → 4 → mọi máy dựng lại một lần.
    `PREFIX_CAP` 400 GIỮ.
  - **Xếp tài liệu theo BM25** (k1 1,2 · b 0,75 — mật độ so với độ dày tài liệu). Đã so 3 cách trên
    sidecar thật: đếm thô → tập tham khảo dày luôn thắng; ưu tiên tên → kéo thứ lạc đề lên. Huynh chốt
    mật độ.
  - **UI:** thẻ tài liệu (môn · tên · "N đoạn" · 1 đoạn trích · "Xem cả N đoạn ›"), 20 thẻ/lượt.
    "Xem cả" → `/viewer/<uri>?q=…` → mở ở trang đang đọc dở, sheet Tìm-trong-tài-liệu bật sẵn câu
    tra, bàn phím không bật. Sheet đếm chính xác + 50 dòng/lượt "Hiện thêm k đoạn". Bất biến có
    test: số trên thẻ = số dòng sheet, đoạn trên thẻ = dòng đầu sheet.
  - **Bẫy lộ ra lúc đo (đã sửa trong beat):** bỏ trần xong, gõ dở "th" (98.789 đoạn khớp) mất
    **414 ms trên Mac** — sắp xếp TOÀN BỘ kết quả + dò `Set`. Viết lại: một lượt duyệt giữ
    count/best mỗi tài liệu (không sắp toàn bộ) + đánh dấu bằng `Uint8Array` → "th" 49 ms, "d" 29 ms.
    **Bài học: bỏ trần là phải đo ca CÂU NGẮN, không chỉ ca từ phổ biến.**
  - **UBS1 (đo cùng máy, so 1.40.1):** dựng lại chỉ mục 21,6 / 22,6 s (mốc 18,8) · câu đủ từ ≤ 37 ms
    ("toi pham" 27–29) · gõ dở "th" 132–144 ms · bộ nhớ màn Tìm 263 → **304 MB (+41 MB)**, đỉnh tạm
    410 MB ~20 s sau khi nạp — vượt ngưỡng +30 của spec, **huynh duyệt nâng lên ~45 MB** · cuộn thẻ
    giật 0,41 %, p95 11 ms. Luồng: thẻ đầu đúng harness, đoạn → trang 24/38, "Xem cả" 200/287 = thẻ,
    "Hiện thêm" hai nơi, back hai nấc, "Xem cả" A → back → B không dính A.
  - **dGen1 (WebView 124, 07/10):** thẻ trên màn vuông 720×720 gọn (~2 thẻ/màn), "Xem cả 200 đoạn" →
    sheet đúng số, bàn phím không bật, chạm dòng → đúng trang 24/38. Bộ nhớ màn Tìm "toi pham" tiến
    trình MỚI, lắng 90 s: **347 MB** (chính 150 + renderer 206) so với 1.40.1 **269 MB** (127 + 149) —
    mốc 1.40.1 là tiến trình đã chạy lâu vì dGen1 tránh `force-stop`, nên phần tiến trình chính (+23,
    UBS1 chỉ +6) không so ngang; renderer +57 MB ≈ 1,5× UBS1, cùng tỉ lệ đã thấy ở v1.38. **Mẹo: cần
    tiến trình mới trên dGen1 mà không `force-stop` → `adb install -r` lại đúng APK** (giữ chỉ mục và
    dữ liệu). Dựng lại chỉ mục chưa có số trọn (khoảng trống giữa hai lượt chụp): 1→35/180 tài liệu
    mất ~7 s vì các tài liệu dày nằm đầu kho.
  - **Bẫy đo:** (1) mẫu bộ nhớ ~10 s sau khi nạp chỉ mục là ĐỈNH TẠM (410 MB), phải chờ ~1 phút mới
    lắng — so cùng thời điểm với mốc cũ. (2) Gboard UBS1 nuốt chữ "u" cả qua `input text` lẫn
    `keyevent 49` → không gõ được "quy dinh"/"co quan"; dùng câu không có "u". (3) Bản release
    KHÔNG đẩy `console.log` ra logcat — APK đo tạm phải bật `loggingBehavior: 'production'` trong
    `capacitor.config.ts` (đã hoàn nguyên). (4) Trên UBS1 vị trí icon Tìm ở thanh nav đổi theo tab
    đang mở (nav "bung khi active").
  - **Review toàn nhánh (agent Opus 5.5, 06/10) bắt 3 lỗi quan trọng — đã sửa, test đỏ trước, kiểm UBS1:**
    (1) `PREFIX_CAP` còn lọt vào câu NHIỀU chữ → "dieu 2", "khoan 2" đếm thiếu, thẻ ≠ sheet → trần nay
    chỉ áp câu một chữ. (2) Ionic DÙNG LẠI trang Viewer đang sống ở tab khác (khớp path, bỏ query) →
    "Xem cả" vào tài liệu đang mở = không có sheet, mất câu tra → link mang mã dùng-một-lần `t`,
    Viewer xử lý ở `useIonViewWillEnter`, mỗi mã một lần (quay lại tab có URL cũ không bật lại sheet);
    cùng cơ chế cho `?p=`. (3) Chạm dòng sheet khi PDF 398 trang chưa nạp → rơi về trang đọc dở
    (337 thay vì 69) → `jumpGate` giữ lệnh nhảy tới lúc dựng xong bố cục; lệnh nhảy thành đối tượng
    `{ page }` nên chạm lại cùng trang vẫn nhảy; pane dưới đổi tài liệu thì xoá lệnh cũ.
    **Bài học: Ionic tab giữ trang sống + khớp view theo PATH → mọi tham số query vào một trang có
    thể đã mount phải xử lý ở view-enter, không chỉ lúc mount.**
  - **Còn mở:** trần 400 tiền tố làm số thẻ < số sheet ở câu MỘT chữ đang gõ (1–2 chữ cái); tên thẻ vẫn là
    tên file (chưa đọc `.display.json`); một file ở hai môn ra hai thẻ.

- **v1.40.1 — ký hiệu dính vào chữ/số phải khớp ĐÚNG (huynh bắt được, 05/10).** Tra "35%" trong
  Luật doanh nghiệp 2020 (PLCTKD/VBQPPL) ra toàn "35"; màn Tìm toàn kho còn không hiện file đó.
  "15/" ra số 15 trơn; "15/5" lẫn "15.5" / "15,5cm".
  - **Hai nguyên nhân chồng nhau:** (1) `tokenize()` vứt mọi ký hiệu → "35%" chỉ còn `35`, lại khớp
    TIỀN TỐ (35, 350, 135…); "15/5" = "15.5" = `15 5`. (2) Màn Tìm toàn kho dừng ở **600 ứng viên
    theo THỨ TỰ KHO** (`CANDIDATE_CAP`) → lấp đầy bằng "35" trơn trước khi tới PLCTKD.
  - **Sửa (hướng A, huynh chốt):** ký hiệu DÍNH vào chữ/số (`% / - + & ° §`; `. , :` chỉ khi nằm
    GIỮA hai chữ/số) → `literalOf()` dựng regex khớp đúng trên văn bản đã bỏ dấu; đoạn không chứa
    ký hiệu bị loại TRƯỚC khi tính vào trần → hết bị cắt theo thứ tự kho. **Chỉ mục KHÔNG đổi** →
    không dựng lại. "." / "," đứng một mình vẫn rỗng; dấu câu cuối câu ("điều 5.") và ngoặc kép
    bỏ qua như cũ; "35 %" / "15 / 5" có dấu cách vẫn khớp.
  - **Verify 2 máy (số y hệt nhau):** "35%" toàn kho **28 đoạn, đoạn nào cũng có 35%**, có Luật
    doanh nghiệp tr.9/74/80/84/95 (trước: 50+ đoạn "35" trơn, không có file đó) · trong Luật doanh
    nghiệp **6 đoạn** đúng 6 điều khoản (trước 11, lẫn) · "15/5" **11** (trước 17, đoạn đầu là
    "15.5.") · "15.5" **2** · "15/" toàn dạng 15/8/2022, 15/4/2025…
  - **Đánh đổi / chưa làm:** nghiêm — "15/5" không khớp "15/05"; tô sáng đoạn trích chưa tô "%".
    Tra số TRƠN rất phổ biến ("35") vẫn có thể bị trần 600 cắt theo thứ tự kho ở màn Tìm toàn kho —
    món xếp hạng riêng, chờ khi gặp.
  - **Mẹo test:** trên UBS1 (WebView mới) từng dòng kết quả lộ ra `uiautomator dump` dạng
    `content-desc="Mở <tài liệu> tại trang N"` → đếm/kiểm không cần cuộn chụp; dGen1 (WebView 124)
    KHÔNG lộ, phải chụp. `adb shell "input text '35%'"` gõ được dấu %.

- **v1.40.0 — nhãn kết quả mang Điều + sheet Tìm-trong-tài-liệu giữ câu tra (04/10).** Hai việc
  rút ra lúc verify OCR; huynh chốt làm luôn dù chưa có góp ý của Gú.
  - **Nhãn:** "Khoản 2 · trang 38" → **"Khoản 2 · Điều 2 · trang 38"** (Điều nào cũng có Khoản 2).
    `displayLabel()` ghép `label` + tổ tiên trong `path` **đi lên tới Điều gần nhất**; không có Điều
    phía trên thì giữ nguyên (không kéo "Chương" vào, và path lạ của worker kiểu heading "Chương II"
    dưới "Chương I" vô hại). Ghép lúc dựng chỉ mục → **`SCHEMA` 2 → 3, mọi máy tự dựng lại MỘT lần**
    ở lần đầu vào màn Tìm sau khi cập nhật. **Báo trước cho Gú** kẻo tưởng app lỗi.
  - **Giữ câu tra:** thân sheet bị gỡ mỗi lần đóng (kể cả sau khi chạm kết quả) nên câu tra mất →
    đưa câu tra ra ngoài, **nhớ theo từng tài liệu trong lần mở Viewer đó**; mở lại với câu cũ thì
    KHÔNG bật bàn phím để kết quả hiện ngay. Màn Tìm toàn kho (tab dưới) vốn đã giữ — không đổi.
  - **Verify 2 máy:** dGen1 + UBS1 — "dac xa" trong Luật SĐ BLHS 2025 ra 8 đoạn nhãn "Khoản N ·
    Điều 2", chạm → nhảy đúng trang, mở lại sheet còn nguyên câu tra + 8 kết quả.
  - **A/B dựng lại cả kho trên UBS1 (cách đo nhẹ: chụp màn ~1 s/lần, không `dumpsys`):** v1.39.2
    **22,1 / 18,7 s** · v1.40.0 **18,8 / 18,8 s** → **không chậm đi**. *Bẫy đo:* lượt đầu đo kèm
    `dumpsys meminfo` mỗi ~0,15 s + `screencap` liên tục ra **26,5 s** — chính công cụ đo đè lên con
    T616. Số "14,0 s" của spike 05/09 đo TRONG code, không gồm vẽ tiến độ + ghi IndexedDB, nên không
    so thẳng với số tính từ lúc chạm tab.
  - **Bẫy test UBS1:** Gboard **tự sửa chữ** khi `adb input text` ("dieu"→"die", "duoc"→"doc") →
    câu tra méo, ra 0 đoạn. Dùng câu ngắn, hoặc kiểm ô nhập trên ảnh chụp trước khi kết luận.
  - CHANGELOG viết bù 1.37.0 → 1.39.2 (trước chỉ ghi ở đây).

- **OCR trang ảnh — Mac verify phía app trên QA (04/10), KHÔNG cần bản app mới.** Worker
  v0.20.1 ghi lại sidecar với chữ OCR (unit `"ocr": true`, hợp đồng ở
  `gu-library-sidecar-schema.md` mục "Unit từ OCR", commit `0ced566`). App v1.39.2 ăn thẳng: chỉ mục
  thấy sidecar đổi `size:lastModified` → tự tách từ lại đúng tài liệu đó; unit còn câu đánh dấu vẫn
  bị loại theo tiền tố; `imageOnly` chỉ đếm tài liệu KHÔNG có unit đọc được nào nên tài liệu LẪN
  (vài trang OCR hụt) không bị đếm là ảnh.
  - **Verify trên dGen1, kho QA — 7/7 ĐẠT** (gõ không dấu vì `adb input text` không gõ được chữ có
    dấu; có dấu hay không đều qua cùng `fold()` nên một đường code):
    1. "tài liệu là ảnh" **13 → 1** (còn `Báo giấy/4_5_2026`, chữ rác bị cổng OOV giữ đánh dấu).
    2. Giáo trình HSPC 398 trang, Tìm-trong-tài-liệu "nguyen tac phap che" → **13 đoạn** — khớp ĐÚNG
       số đếm độc lập từ sidecar (worker ước ~11) · chạm → **trang 21/398**, đúng đoạn trên trang.
    3. Không dấu ra cùng kết quả.
    4. Luật SĐ BLHS 2025 "dac xa" → **8 đoạn** tr.37–39 · chạm "Khoản 2 · trang 38" → **38/48**.
    5. NQ Đ65 "an treo" → **50+** (sidecar 53, trần 50) · nhãn "Điều 1 · trang 2", "Khoản 3 · trang 3"
       → cấu trúc Điều/Khoản nhận từ chữ OCR hiện được.
    6. Ảnh báo 14/4 "trach nhiem hinh su" → **1 đoạn trang 1** (đoạn trích còn "vê việc", "đôi với" —
       lỗi dấu OCR, tra không dấu không ảnh hưởng).
    7. **Hiệu năng:** dựng lại CẢ KHO từ đầu (cần gạt Cài đặt) **~19,5 s / 180 tài liệu**; renderer
       đỉnh **560 MB thoáng qua** ở cuối lúc dựng → ổn định tổng (chính + renderer) **~371 MB =
       +112 MB so Home** (05/09 đo 433 MB — điều kiện không y hệt, chỉ kết luận được "không tệ
       hơn"); logcat không lmkd/OOM/crash. Tra "ton thuong than kinh" trong Giám định (6.820 unit)
       ra tức thì, khớp cả chữ OCR sai dấu "Tôn thương" lẫn "Tổn thương". Cuộn kết quả: 359 khung,
       giật **2,8%**, p95 **21 ms**. Mở app thường: cập nhật chỉ mục ~1,3 s.
    Kèm: 0 ký tự `Ð`/`ð` trong 12 sidecar OCR (chốt map `Ð→Đ` của Mac có hiệu lực).
  - **Lệch với mô tả của worker — đều KHÔNG phải lỗi:** (a) app **không tô sáng trên trang** — pdf.js
    vẽ canvas, app chưa dùng `bbox` ở đâu; chạm kết quả chỉ nhảy trang; (b) nhãn kết quả chỉ in `label`
    ("Khoản 2"), không in `path` ("· Điều 2").
  - **Prod:** Atomman bật 04/10 12:41, xong 13:08 — 677/680 trang có chữ, 3 giữ đánh dấu (đúng 3 trang
    như QA), 11/12 sidecar ghi lại, "tài liệu là ảnh" Prod sẽ **12 → 1**. Máy Gú chỉ phải tách từ lại
    11 file (KHÔNG dựng cả kho) — theo số dGen1 là ổn. **Chưa verify tận tay trên máy Gú.**
  - **Việc phía app có thể làm sau (CHƯA làm, chờ tín hiệu thật từ Gú):** nhãn kết quả hiện `path`
    ("Khoản 2 · Điều 2"); gắn nhãn "chữ nhận dạng tự động" cho kết quả `ocr: true`; trên màn vuông
    dGen1 bàn phím che quá nửa sheet Tìm-trong-tài-liệu, và **đóng sheet là mất câu tra**.
  - **Bẫy lúc test (máy dGen1):** (a) màn đen do WebView không bind được tiến trình con lặp lại sau
    chuỗi `force-stop` → reboot là hết (bẫy đã biết, xem v1.38.0 verify); (b) reboot xong máy lại
    hỏi quyền USB debugging — huynh bấm Cho phép rồi mà adb vẫn báo `unauthorized` → **`adb
    kill-server` rồi chạy lại** mới nhận; (c) phím ESC (`keyevent 111`) **đóng luôn sheet** chứ
    không chỉ ẩn bàn phím — muốn ẩn bàn phím thì chạm vào dòng "N đoạn khớp".

- **v1.39.2 — tra nhiều chữ BẮT BUỘC LIỀN NHAU (Gú báo qua huynh).** Tra "là công dân" ra cả
  *"Lỗi kỹ thuật **LÀ** lỗi do sai sót… **ĐÁNH** máy… văn bản **CÔNG** chứng"*. Hai lỗi khác nhau
  chồng lên nhau:
  1. **`search()` là AND thuần** — đoạn nào chứa ĐỦ các chữ ở BẤT KỲ đâu là khớp. Cụm liền nhau
     chỉ được ưu tiên khi xếp hạng, không phải điều kiện.
  2. **Gõ CÓ DẤU không thu hẹp được gì** — index chỉ lưu dạng bỏ dấu, mà `fold("công")` và
     `fold("cộng")` ra **cùng** chuỗi `cong`; `fold("đánh")` = `danh` nên khớp tiền tố `dan`.
     Đây là hệ quả cố hữu của tra-không-dấu, không sửa riêng được.
  → Sửa (1) thì (2) tự hết phần lớn: bắt liền nhau thì *"**Cộng** hòa… **là** thành viên"* rớt ngay.
  - **Cách làm — KHÔNG phình index:** bảng token vẫn dùng để **lọc thô**, rồi `phraseAt()` xác nhận
    liền-nhau trên tập ứng viên. So theo **TOKEN** chứ không phải chuỗi con, nên "là,\ncông dân"
    (dấu phẩy + xuống dòng) vẫn tính là liền — chuỗi con thì hụt ngay. Lưu vị trí token vào index
    sẽ phình mạnh (đang 24,6 MB / +130 MB heap) nên không làm.
  - **Tô sáng đổi theo:** trước tô RỜI RẠC từng token khớp (nên "đánh" bị tô khi tra "dân"), nay tô
    **nguyên cụm thành một vệt**.
  - **BẪY TỰ GÂY, đã sửa trong cùng beat:** thêm `SCAN_CAP` chặn tách-từ nhưng đếm nhầm — đếm CẢ
    những đoạn bị loại bằng phép giao rẻ tiền, nên trần cháy trước khi kịp xét. Kết quả trên máy
    tụt **50+ → 7**, và tệ hơn: kết quả phụ thuộc THỨ TỰ TÀI LIỆU chứ không phải độ liên quan.
    Sửa thành **chỉ đếm việc đắt** (số đoạn thật sự đem đi tách từ) → 50+ trở lại.
  - **Verify trên UBS1:** màn Tìm toàn kho — "la cong dan" ra 50+ đoạn, mọi đoạn tô liền một vệt
    "là công dân"; **màn Tìm-trong-tài-liệu — đúng ca Gú báo: 32 đoạn → 1 đoạn**, đoạn còn lại là
    *"1. Là công dân Việt Nam không quá 70 tuổi; · Khoản 1 · trang 6"*.
  - **Đánh đổi đã chọn:** tra nhiều chữ nay **NGHIÊM** — "sử dụng quy hoạch" không còn khớp
    *"nguyên tắc sử dụng đất phải đúng quy hoạch"*. Nếu Gú thấy chặt quá thì món tiếp theo là thêm
    một mục "các đoạn có đủ chữ nhưng nằm rời" bên dưới, chưa làm vì chưa có ai kêu.

- **v1.39.0 — TÌM TRONG MỘT TÀI LIỆU (từ góp ý THẬT của Gú).** Gú dùng v1.38.1 rồi phản hồi:
  tìm toàn kho tốt, nhưng đang mở một quyển thì muốn tra ngay trong quyển đó. Đây là friction
  quan sát được từ người dùng thật — đúng loại tín hiệu §8 vẫn chờ.
  - **Chế độ đơn:** icon 🔍 nằm **CÙNG HÀNG** với ô "Tới trang…", bên trái nó. Gú nói "ở dưới chỗ
    Nhảy tới trang" nhưng chọn cùng hàng vì thêm hàng riêng ăn ~40px chiều cao vùng đọc — đáng kể
    trên màn **vuông 480dp của dGen1**. Huynh chốt phương án này.
  - **Chế độ split:** chữ **"Tìm"** cạnh **"Đổi"** trên vạch chia, tra **pane DƯỚI** (pane tra cứu)
    đúng như Gú xin. Pane trên trong split CHƯA có — Gú không xin, không tự thêm.
  - **Kết quả là SHEET ĐOẠN TRÍCH, KHÔNG phải thanh ‹ › kiểu Ctrl+F.** Lý do kỹ thuật, không phải
    thẩm mỹ: pdf.js render ra **canvas, không có lớp text** → **không tô sáng được chữ khớp trên
    trang**. Bấm › nhảy tới trang 47 rồi phải dò bằng mắt trên trang luật dày là hụt; đoạn trích
    chính là thứ thay cho tô sáng.
  - **Không dựng engine mới:** tái dùng nguyên `indexDoc` + `search` + `makeSnippet` của v1.38.0.
    Index MỘT tài liệu ≈ đọc 1 sidecar (~50ms) + tách từ (~30ms) → Viewer **không** phải nạp chỉ
    mục toàn kho (~130 MB heap). `src/search/docIndex.ts`.
  - Tài liệu là ảnh scan → sheet nói thẳng *"tài liệu này là ảnh chụp/scan — chưa tra được chữ"*,
    khác hẳn ca "không tìm thấy".
  - **HAI BẪY React đã vấp:** (a) đặt state đồng bộ trong effect để reset ô nhập → lint bắt, sửa
    bằng cách tách thân sheet ra component có `key` theo tài liệu, state tự tươi; (b) **`autoFocus`
    KHÔNG ăn trong `IonModal`** — sheet mở mà bàn phím không bật, phải chạm thêm một nhát. Sửa bằng
    focus hoãn 350ms cho sheet trượt xong.
  - **GỠ hàng "Đo hiệu năng (debug)" khỏi Cài đặt** (huynh xác nhận không dùng). Suốt v1.37→v1.39
    toàn việc đo hiệu năng nhưng đo bằng `adb dumpsys`/`gfxinfo`, chưa mở modal đó lần nào; mà đây
    là màn Cài đặt của Gú, không phải ngăn kéo dev.
    **CHỈ gỡ LỐI VÀO — bộ đo `src/perf/perf.ts` GIỮ NGUYÊN** (vẫn cắm vào 16 chỗ trong `PdfView` /
    `ImportDestinationFlow` / `FolderDocRow`): gỡ nó ra phải sờ read-path để đổi lấy 0 lợi ích, mà
    nó vốn rẻ (`performance.now()` + Map trong RAM, tối đa 30 mẫu, không ghi file).
    `PerfDebugModal.tsx` giữ lại nhưng **không ai import** → Vite tree-shake hẳn khỏi bản dựng
    (kiểm: nhãn "Khởi động → Trang chủ" không còn trong bundle). Cần lại thì cắm lại **một dòng**
    trong `SettingsPage`; giữ file cũng để `FLOW_LABELS`/`FLOW_ORDER` của `perf.ts` không thành
    export chết.
  - **Verify tay trên UBS1 (6GB):** đơn — icon đúng chỗ, gõ "toi pham" ra 50+ đoạn của RIÊNG tài
    liệu đó, chạm kết quả nhảy đúng **trang 64/322**; split — "Tìm" tra đúng tài liệu pane dưới
    (14 đoạn, nhãn "Slide 35 · trang 35"), không lẫn sang pane trên; bàn phím tự bật sau khi sửa.
    Huynh duyệt và merge 07/09; tag `v1.39.0`, sửa lại thành **`v1.39.1`** (xem bẫy "hai APK
    cùng versionName" ở §6 — bản .0 đã dựng trước lúc gỡ hàng "Đo hiệu năng"). **ĐÃ LÊN MÁY GÚ**
    theo bản **v1.39.2** ngày 08/09 (một APK mang cả tìm-trong-tài-liệu lẫn bản vá cụm-liền-nhau).
    Prod nay **bắt kịp main**, không còn bản nào treo.

- **v1.38.1 — sửa lỗi index nhầm `IMAGE_PAGE_MARKER` (lỗi của chính v1.38.0).**
  App KHÔNG hề biết marker này nên coi nó là chữ. Hậu quả: 13 tài liệu QA / 12 Prod nằm trong
  chỉ mục như thể tra được, gõ chữ trong đó thì không ra gì mà cũng không có dấu hiệu nào báo,
  cộng thêm token rác trong bảng.
  - Sửa: `isReadableText()` loại cả chuỗi rỗng lẫn marker; đếm riêng **`imageOnly`** = sidecar CÓ
    đơn vị nhưng KHÔNG đơn vị nào đọc được chữ (khác hẳn ca sidecar rỗng/hỏng — đó là lỗi worker).
  - **Nói ra cho người dùng biết** thay vì im lặng: màn Tìm hiện "đã đọc N tài liệu · M tài liệu
    là ảnh, chưa tra được chữ", và khi không tìm thấy gì thì nhắc thêm dòng đó.
  - **`SCHEMA` chỉ mục 1 → 2** để mọi máy tự dựng lại — mảnh cũ đang mang token rác, không vá
    tại chỗ được.
  - **ĐÃ XÁC NHẬN TRÊN MÁY (dGen1, 05/09) — và lần đoán đầu SAI.** Đệ đặt hằng số bằng chính chuỗi
    `'IMAGE_PAGE_MARKER'`; đọc thẳng sidecar trong kho thì giá trị thật là **tiếng Việt kèm số
    trang**: `"[trang ảnh scan — chưa có lớp văn bản] (trang 12)"`. `IMAGE_PAGE_MARKER` chỉ là
    **TÊN HẰNG SỐ trong source worker**, không phải giá trị — Ops doc gọi tên nó mà không ghi giá
    trị nên ai đọc cũng sẽ đoán nhầm y hệt. Vì có đuôi `(trang N)` nên phải khớp **TIỀN TỐ**.
    **Đã bổ sung giá trị thật vào `gu-library-sidecar-schema.md`** (khớp 3 nơi).
  - **Ba nguồn độc lập cùng ra 13** trên kho QA: phiên worker đếm · `grep -rl 'trang ảnh scan'`
    trên máy · và bộ đếm `imageOnly` của chính app hiện *"đã đọc 178 tài liệu · 13 tài liệu là
    ảnh, chưa tra được chữ"*. Token rác cũng sạch: gõ "scan" nay ra 6 đoạn thật
    ("Scandinavia"), trước đó cả 13 tài liệu ảnh đều khớp.

- **v1.38.0 — TÌM KIẾM TOÀN VĂN (mở Phase 2 lớp tri thức).** Màn Tìm từ bề mặt rỗng thành tra
  thật: gõ tới đâu tìm tới đó, kết quả là ĐOẠN TRÍCH có tô sáng kèm môn/tài liệu/nhãn/trang, chạm
  là mở đúng trang (`/viewer/<uri>?p=N`). **Gõ KHÔNG DẤU ra kết quả CÓ DẤU** — yêu cầu gốc của
  spec §7. Huynh test tay rồi duyệt và merge 05/09; tag `v1.38.0`.
  **ĐÃ LÊN MÁY GÚ** — huynh đẩy bản **v1.38.1** sang Prod ngày 05/09, và chính từ đó Gú phản hồi
  xin thêm "tìm trong một tài liệu" → thành v1.39.0.
  - **Chỉ mục nằm trong IndexedDB của máy, KHÔNG vào cây Syncthing** (spec §4.3 dữ liệu phái sinh).
    Hỏng thì xoá dựng lại — có cần gạt **"Dựng lại chỉ mục tìm kiếm"** trong Cài đặt.
  - **`SafPlugin.listFolder` nay trả thêm `size` + `lastModified`** trong CÙNG cursor (không tốn
    thêm vòng SAF). Đây là dấu vân tay để chỉ đọc lại file đã đổi. **`-1` = provider không trả cột
    đó → phải coi là ĐÃ ĐỔI, tuyệt đối không coi hai cái "không biết" là bằng nhau.**
  - **Số đo trên UBS1 (6GB, kho QA 178 tài liệu · 147.777 đơn vị · 20,8M ký tự):**
    | | |
    |---|---|
    | dựng lần đầu | **14,0 s** (đọc 63% · tách từ 35%) — có màn tiến độ |
    | lần mở sau | vào thẳng ô nhập; lối tắt "kho không đổi" khỏi đụng IndexedDB |
    | tra một từ | **1–3 ms** |
    | chỉ mục | **24,6 MB** trong IndexedDB |
    | bộ nhớ màn Tìm | **303 MB** lắng · đỉnh tạm **389 MB** (nền Home 174 MB) |
  - **Đọc sidecar bằng `Saf.readFile`, KHÔNG phải fetch qua local-server** — ngược với suy đoán ban
    đầu, đo được 8,7 s so với 14,2 s cho 178 file. Bài học OOM v1.4.1 là về **MỘT** file 64 MB dựng
    String ~170 MB; sidecar trung bình 330 KB nên không chạm trần, còn fetch trả giá mỗi file
    (probeReadable + một vòng HTTP × 178). **Luật: nhiều file nhỏ → bridge, một file lớn → fetch.**
  - **Đã verify tay trên máy:** gõ "dat dai" ra 50+ đoạn tô đúng cả `ĐẤT ĐAI`/`Đất đai`/`đất đai` ·
    chạm kết quả mở đúng trang 290/667 và 31/46 · lần mở sau không dựng lại · chạm `mtime` một
    sidecar thì chỉ cập nhật chứ không dựng lại từ đầu.
  - **CÒN TREO, chưa làm trong beat này:**
    1. **Chỉ mục nằm lại trong RAM sau khi rời màn Tìm** (Ionic giữ trang sống) → app ôm thêm
       ~130 MB tới hết phiên. Chưa thấy hại trên máy 6GB nhưng là món đầu tiên nên gỡ nếu Gú kêu ì.
    2. **Xếp hạng còn thô** (nguyên cụm > khớp sớm > đơn vị ngắn), chưa có TF-IDF, và trần 50 kết
       quả nên chưa biết tổng thật.
    3. **Cross-link tới Điều (spec §8) chưa làm** — chỗ đắt của nó không phải nhận diện tham chiếu
       mà là làm cho nó BẤM ĐƯỢC: Viewer render bằng pdf.js ra canvas, không có lớp text.
    4. **Kho Prod của Gú khác kho QA** (QA 178 tài liệu, Ops doc ghi Prod ~107) → lần dựng đầu bên
       Prod sẽ nhanh hơn, nhưng chưa đo.
  - **SỐ OCR ĐỆ BÁO 05/09 LÀ SAI — đã sửa ở v1.38.1.** Đệ đếm "tài liệu rỗng text" bằng tiêu chí
    `text` RỖNG THẬT → ra 1/178. Phiên worker đếm bằng tiêu chí đúng (mọi unit là
    `IMAGE_PAGE_MARKER`) → **QA 13/178 (7,3%) · Prod 12/113 (10,6%)**. Hai số khác nhau vì
    **marker là chuỗi KHÔNG rỗng**, nên v1.38.0 đã **index marker như chữ thật**: tài liệu ảnh
    nằm trong bảng như thể tra được, gõ gì cũng không ra, lại đẻ token rác. Xem v1.38.1.
  - Chi tiết spike dẫn tới thiết kế này: `Docs/perf/2026-09-05-spike-search-index.md`.

- **v1.38.0 verify trên dGen1 (05/09) — CHẠY ĐÚNG, kèm 3 bài học về máy này.**
  Dựng chỉ mục 178 tài liệu · nạp lại sau reboot vẫn đúng · gõ "dat dai" ra 50+ đoạn tô đúng ·
  cần gạt "Dựng lại chỉ mục" hoạt động (lần đầu bấm thử).
  - **Bộ nhớ (chính + renderer):** Home sạch **250 MB** → màn Tìm **433 MB** (**+183 MB**).
    So với UBS1: 174 → 303 (+129 MB). Chỉ mục tốn nhiều hơn trên dGen1 — WebView 124 cũ hơn,
    máy khác lớp. 433 MB trên máy 7,59 GB là thoải mái.
  - **BẪY 1 — MÀN ĐEN sau nhiều lượt `am force-stop` (KHÔNG phải lỗi app).** Log của chính tiến
    trình app: `cr_ChildProcessConn: Failed to establish the service connection` + `Fallback to
    …SandboxedProcessService1` → WebView KHÔNG bind được tiến trình con sandbox → không có
    renderer → màn đen, dù activity vẫn resumed, RAM còn 5 GB, không lmkd, không crash.
    **`am force-stop com.android.webview` KHÔNG cứu được. REBOOT máy thì hết.** Chỉ xuất hiện sau
    chuỗi force-stop liên tiếp do adb — người dùng thật không gặp. Gặp lại thì reboot, đừng đi
    tìm bug trong JS.
    *Sửa 08/10 (e2e thử lại từ dGen1 vừa reboot):* **một** lần `am force-stop` khi renderer đang
    chạy đã đủ — app mở lại 0,7 s sau thì `ActivityManager` từ chối dựng renderer (`Unable to launch
    app … SandboxedProcessService0:0: process is bad`). `adb install -r` lại đúng APK cũng **không**
    gỡ được. Nên "người dùng thật không gặp" chưa chắc: bấm "Buộc dừng" trong Cài đặt dGen1 nhiều
    khả năng gây y hệt (chưa thử tay). Lỗi nền tảng (ethOS/WebView 124), không phải lỗi app.
  - **BẪY 2 — tên gói WebView KHÁC THEO MÁY.** UBS1 là `com.google.android.webview`, dGen1 là
    `com.android.webview`. Script đo bộ nhớ hard-code tên gói của UBS1 nên trên dGen1 nó không
    tìm được renderer (may là có guard nên nó DỪNG chứ không báo số thiếu). Khớp theo `*webview*`.
  - **BẪY 3 — màn VUÔNG 480dp chật chiều dọc.** Home: mục "Môn học" bị thanh nav cắt ngang ngay
    từ đầu. Màn Tìm: bàn phím ăn quá nửa màn, chỉ còn chỗ cho ~1 kết quả. Không phải lỗi, nhưng
    là ca bố cục chưa từng có trong dự án — cân nhắc khi làm UI về sau.

- **v1.37.0 — Book Press raster.** Huynh duyệt và merge 04/09; tag `v1.37.0`.
  **ĐÃ LÊN MÁY GÚ** — đi theo bản v1.38.1 đẩy sang Prod ngày 05/09 (một APK mang cả hai beat).
  *(Lúc merge có ghi "chưa lên máy Gú" và nghiệm thu mới trên MỘT máy QA là UBS1 — sau đó huynh
  đẩy cùng v1.38.1.)*
  Beat THÍ ĐIỂM cho hướng gáy-sách-raster bàn ngày 04/09: lấy máy ép làm miếng nhỏ nhất kiểm được
  cả chất asset lẫn perf raster trên WebView mà không đụng kệ. `BookPress.tsx` đổi từ SVG tự vẽ sang
  3 sprite cắt từ MỘT tấm ảnh Higgsfield bằng `scripts/make-press-sprites.py`.
  - **Trạng thái thành LIÊN TỤC** theo số tài liệu (bản SVG chỉ có 3 nấc 0 / 1–4 / ≥5). Phép ánh xạ
    tách ra `src/home/press.ts` — thuần, 12 test, cùng lối `shelf.ts`. Đổi khổ = sửa đúng `PRESS_H`.
  - **`PRESS_W` giữ ĐÚNG 83 như bản SVG.** Thử 122 rồi 88: cả hai đều bị packShelves đẩy xuống một
    tầng gần như trống (kho QA tầng 2 chỉ còn ~90px). Ảnh máy ép vốn bè ngang hơn hình SVG cũ nên
    muốn to hơn là phải chấp nhận kệ đẻ thêm tầng — đo được, không phải suy.
  - **Gate máy 6GB — ĐO 04/09 trên UBS1** (Android 14, RAM 5.89 GB, 720×1600 @320dpi, kho QA).
    A/B cùng máy, cùng kho, 3 lượt mỗi bản, PSS = chính + renderer:
    | | v1.36.0 (SVG) | v1.37.0 (raster) |
    |---|---|---|
    | PSS Home (trung vị) | **173 MB** (175/171/173) | **174 MB** (176/173/174) |
    | Janky frames khi cuộn kệ | 0.40% (0.81/0.40/0.40) | 0.41% (1.21/0.41/0.40) |
    | p90 / p95 khung | 11 / 11 ms | 11 / 11 ms |
    | APK | 4.97 MB | 5.08 MB (**+115 KB**) |
    → Chênh 1 MB nằm gọn trong dải dao động của CHÍNH nó (171–176). **Raster không tốn thêm gì
    đo được.** Chạm mở "Chưa phân loại" verify tay: đúng.
  - **Prompt sinh ảnh gốc (giữ để dựng lại được):** *"Product photograph of an antique cast-iron and
    dark walnut wooden book binding press (book press / nipping press), shot perfectly straight-on
    from the front, orthographic, symmetrical and centred. Dark aged wood with warm grain, aged brass
    fittings, a turned brass screw with a horizontal handle bar across the top, two vertical posts, a
    heavy flat base plinth, and a small blank brass nameplate on the front of the base. The press is
    EMPTY: absolutely no paper, no sheets, no book between the platen and the base. The brass
    nameplate is completely BLANK: no text, no letters, no engraving. Soft even studio lighting, warm
    museum-object look. Isolated on a plain flat white background. Sharp focus, high detail, 4K."*
    Model nano-banana qua Higgsfield, tỉ lệ 3:4. Ảnh gốc 6MB KHÔNG commit — chạy lại script với ảnh
    mới nếu cần đổi art.
  - **BA CÁI BẪY ĐÃ VẤP TRONG BEAT NÀY (đọc trước khi làm miếng raster tiếp theo):**
    1. **Tách nền bằng flood-fill từ biên thì vùng KÍN bị coi là vật thể.** Ô trống giữa xà–hai
       trụ–đế là vùng kín → lần đầu ra một mảng TRẮNG ĐỤC chắn ngang máy ép. Phải gieo thêm mầm
       nền ở TRONG ô đó (`WINDOW_SEED`). Cùng bẫy lần hai: xoá bàn ép RỒI mới tách nền cũng hỏng —
       phải tách nền trên ảnh GỐC rồi mới thay hàng.
    2. **Ngưỡng tách nền phải cắt được BÓNG ĐỔ studio, và nó nằm THẤP chứ không cao.** 228 giữ
       nguyên bóng thành mảng trắng cạnh đế; 185 mới sạch. Cách kiểm không cần mắt: đế sau khi tách
       phải ĐỐI XỨNG quanh cột tâm của xà (897) — ở ngưỡng 228 đế chạy tới x1791, lệch hẳn.
    3. **Máy có HAI `sandboxed_process0`** (app khác cũng xài WebView). `ps` chỉ hiện uid cách ly
       (`u0_i9017`) nên KHÔNG suy ra chủ; chỗ duy nhất nói ai là chủ là `dumpsys activity processes`,
       ghi dạng `u0a<uid-app>i<n>`. Lấy `head -1` của `ps` là đo nhầm app khác — đã đo nhầm thật.
       *(Bẫy anh em với bài học S20 FE, nhưng cách gắn UID ở đó KHÔNG áp dụng được cho máy này.)*
  - **BẪY THỨ TƯ, quan trọng nhất, áp cho CẢ APP: WebView KẸP CỠ CHỮ TỐI THIỂU ~8px — nhưng chỉ
    với chữ đặt bằng CSS.** Bảng đồng của máy ép cần chữ ~5px. Đặt `fontSize: 4.4px` trên `<div>`
    thì WebView âm thầm nâng lên ~8px, chữ tràn khỏi bảng (huynh bắt được trên máy). Đặt ĐÚNG cỡ
    đó trong `<svg viewBox>` — cỡ chữ tính bằng user unit rồi cả khung mới thu nhỏ — thì KHÔNG bị
    nâng. *Bằng chứng, hai lần đo mà hộp bảng khớp đúng số trong code:* bản `<div>` bảng 65 CSS px,
    chữ nominal 4.4px (đáng lẽ ~31px) **tràn khỏi 65px**; bản `<svg>` bảng 66 CSS px, chữ rộng
    **40 px, lề 13px mỗi bên** — đúng cỡ 23 user unit × 0,243 ≈ 5,6px như đặt.
    → **Luật giữ về sau: chữ nhỏ hơn 8px BẮT BUỘC đi đường SVG có viewBox, không dùng CSS
    font-size.** (Đường khác là chỉnh `WebSettings.setMinimumFontSize(1)` ở tầng native — sửa được
    cả app nhưng đụng vỏ app, không làm trong beat áp da này.) Bản SVG cũ vốn đã đúng đường này;
    lỗi sinh ra đúng lúc đệ đổi nó sang `<div>`.
  - **Hai lỗi tự gây nữa, đã sửa, ghi lại vì dễ tái phạm:**
    (a) đệ đổi chữ trên bảng thành "CHƯA ĐÓNG GÁY" theo bản vẽ AI, trong khi bản gốc ghi
    "Chưa phân loại" cho khớp tên folder dùng ở Import / "Chuyển tới…" — beat áp da KHÔNG được
    đổi chữ; (b) `overflow:hidden` trên bảng XÉN MẤT DẤU tiếng Việt ("ĐÓNG GÁY" ra "ĐONG GAY"),
    vì dấu nhô cao hơn thân chữ — chặn tràn phải bằng cỡ chữ chứ không bằng kéo.
    Và (c) khối hai dòng chữ CAO HƠN bảng thì phép căn giữa ra số ÂM, nét trên chọc lên khỏi mép —
    nay `INK_TOP`/`INK_BOTTOM` tính trong `press.ts` và có test chặn.
  - **Còn để ngỏ:** xấp giấy vẫn là khối CSS phẳng cạnh cỗ máy chụp thật — hợp mắt ở khổ 83px nhưng
    là chỗ chênh chất liệu rõ nhất nếu sau này phóng to.

### 8.2 Worker *(Atomman ghi)*

- **Search của app (từ v1.38.0) ăn thẳng `units[]` trong sidecar:** mỗi đơn vị là một
  kết quả tra được, hiện kèm `label` (vd "Điều 5", "Slide 12") và `page`, chạm là mở PDF
  đúng trang.
- **Hệ quả vận hành của search (quan trọng khi sửa sidecar):** app đọc `units[].text`,
  `label`, `page`, và **cache chỉ mục theo `size` + `lastModified` của file sidecar**.
  Ghi đè sidecar → mọi máy Android đọc lại và dựng lại chỉ mục **riêng file đó** (đúng
  thiết kế). Ghi đè hàng loạt thì máy Gú sẽ có một lượt cập nhật chỉ mục dài — cân nhắc
  chia đợt nếu số file lớn. Loạt v0.14.0–v0.16.0 đụng 19 + 7 + 26 file nên không cần chia.
  **Chất lượng `units[]` giờ nhìn thấy được bằng mắt thường**, không còn là dữ liệu nằm im
  — đây là lý do cả ba beat vừa rồi đều đáng làm.
- **v0.20.0 — OCR trang ảnh (2026-10-04).** Làm theo spike `Docs/spikes/2026-10-03-ocr-scope-and-engine.md`
  §6 + các chốt của Mac (map `Ð→Đ`/`ð→đ`, field tùy chọn `ocr: true`, cổng < 20 ký tự /
  conf < 60 / OOV > 15 % với từ vựng cố định, chỉ tài liệu có câu đánh dấu, Tesseract best
  200→300 dpi). **QA:** bật 2026-10-04 01:40 (`workers: 2`), xong 02:10 — 844 trang: 841 ra chữ, 3 giữ đánh dấu (2 trang trắng giáo trình + ảnh báo `4_5_2026` chữ rác); 12/13 sidecar ghi lại; không vòng nào trễ. *Giám định pháp y* phình 47 KB → 2,1 MB (6.820 unit từ bảng). **Mac verify QA: ĐẠT** (04/10,
  dGen1: 13 → 1 tài liệu ảnh, tra có/không dấu khớp, nhảy đúng trang, dựng lại 180 tài liệu
  ~19,5 s, RAM đỉnh 560 MB, không OOM). **Prod:** bật 04/10 12:41, xong 13:08 — Luật SĐ BLHS
  2025 xong đầu tiên; 680 trang: 677 ra chữ, 3 giữ đánh dấu (cùng 3 trang như QA); 11/12
  sidecar ghi lại; 0 lỗi. Một vòng trễ 3 phút (vòng 13:01 dài 3:22 vì 6 ảnh báo OCR hai lần
  200→300 dpi; ngân sách chỉ chặn *khởi* trang mới) — **đã sửa ở v0.20.2** (chỉ khởi trang
  mới trong 75 s đầu).
  Gate trước Prod đã chạy: nguyên nhân launcher kẹt đã rõ và **đã sửa** (`.venv` chuyển sang
  Python python.org 04/10, xem §3), thử tải sạch ở cả N=2 lẫn N=4.
- Worker **v0.19.0** — hai task rclone đã triển khai và đang chạy; OAuth Drive đã setup.
  **Không còn nợ hạ tầng.** Beat gần đây: ảnh→PDF 1 trang (v0.12.0), archive gốc
  `.doc`/`.ppt` thay vì xóa (v0.13.0), dựng lại cấu trúc slide (v0.14.0),
  chuyển font cũ VNI→Unicode (v0.15.0),
  chuẩn hóa text mọi đường vào (v0.16.0).
- **Loạt vận hành 09/2026 (v0.16.1 → v0.19.0), xuất phát từ sự cố `_print/` không lên Drive
  6 ngày (21→26/09):** đồng hồ Atomman lệch + script dừng vì một dòng NOTICE (§6). Đã:
  sửa nguồn giờ (`time.google.com`), vá script chỉ phán theo exit code (v0.16.1), thêm
  cảnh báo Zalo (v0.17.0, setup + nhận tin thử 29/09), tin tiếng Việt ghi rõ lỗi gì + cách
  xử (v0.18.0), báo bù sau mất mạng/cúp điện (v0.19.0). Bài học: **tự-thử-lại thôi chưa
  đủ** — sync chết 6 ngày mà không ai biết, vì lỗi chỉ nằm trong log.
- **Phép thử giới hạn 7 ngày của Zalo Bot — XONG 08/10:** thử sớm thay vì chờ tin backup
  11/10: 9 ngày sau lần nhắn bot cuối (29/09) gửi `sendMessage` → `ok:true`, huynh nhận được.
  **Zalo Bot không giới hạn 7 ngày** (ghi ở §3). Bot sắp dùng thêm cho duyệt bài SquarePilot
  (Mac) — hướng dẫn bàn giao: `Docs/zalo-bot-guide.md`.
- **Nợ Phase 2 "re-extract nguồn `.doc`/`.ppt` đã archive" — ĐÃ TRẢ (v0.14.0), nhưng khác
  cách đặt cọc.** Đo trước khi làm cho ra ba điều không lường:
  1. `.doc` **không** degrade — hai bộ luật `.doc` vẫn parse ra `legal` đủ 1717/912 unit.
     Chỉ `.ppt` (slide) mới hỏng. Phạm vi thật: **19 tài liệu** (QA 7, Prod 12), không
     phải hàng trăm. Tổng số sidecar degrade là 50/178 (QA) và 32/113 (Prod), nhưng phần
     lớn là **PDF gốc dạng văn xuôi** — vốn không có cấu trúc để cứu, không phải nợ này.
  2. Prod có **15 tài liệu gốc-OLE trong kho nhưng chỉ 6 nguồn trong archive** → 9 tài
     liệu mất nguồn (xử lý trước v0.13.0, hồi đó còn xóa gốc). Re-extract từ archive
     không chạm tới được.
  3. Vì vậy chọn cách **gom lại từ chính sidecar** thay vì đọc lại nguồn: `page` bê
     nguyên nên không thể lệch trang, và vá được cả 9 ca mất nguồn. Archive **không cần
     dùng tới**, nhưng vẫn giữ (nguồn OOXML còn giá trị nếu sau này muốn speaker notes).
  Verify: QA áp trước, xong mới tới Prod; kiểm ngược trên chính PDF trong kho —
  **515/515 unit (QA 140, Prod 375) có text nằm đúng trang nó trỏ tới**, không mất chữ,
  `validate_sidecar` sạch, chạy lại ra `targets=0`.
- **Mồ côi trong archive (tín hiệu, KHÔNG xóa):** QA có 2 nguồn đã archive mà không tìm
  thấy cặp `pdf`+`json` tương ứng trong kho — `BÀI GIẢNG LUẬT KINH TẾ-2.ppt` và
  `2022-11-Luat So huu tri tue - HN lan 3-2.doc`. Nhiều khả năng Gú đã xóa/đổi tên tài
  liệu trong kho sau khi worker xử lý. Prod map đủ 6/6.
- **Một sidecar hỏng sẵn ở QA (có từ trước, chưa đụng):** `Chưa phân loại\Giám định pháp
  y, tâm thần.json` thiếu `schemaVersion` + `title` → `validate_sidecar` fail. Có `.pdf`
  đi kèm. Không phải do beat này; cần soi riêng. Prod: 113/113 sidecar hợp lệ.
- **Nợ font cũ VNI-Times — ĐÃ TRẢ (v0.15.0).** Text sidecar ra dạng
  `"CHÖÔNG XV — MIEÃN, GIAÛM"` nên gõ "miễn giảm" không khớp. Thực tế là **6 deck chứ
  không phải 5** — `Bai 11` cũng có 645 ký tự VNI (chỉ ~9% nên chỉ số tỉ-lệ-ký-tự ban đầu
  không bắt được); tất cả nằm trong `Hình sự phần chung\Slide tổ HS\`. Cộng 1 đoạn lẫn
  VNI trong `Ôn thi\GIÁO TRÌNH HSPC` → **7 tài liệu, 224 unit** đã chuyển trên Prod.
  Nguồn `.ppt` trong archive được dùng làm **trọng tài**, không phải nguồn text: convert
  `.ppt`→`.pptx` bằng LibreOffice giữ nguyên tên font `VNI-Times` ở từng run, xác nhận
  chỗ nào VNI chỗ nào Unicode. Text vẫn lấy từ sidecar tại chỗ nên `page` không đổi.
  Verify: `page`/`bbox`/`label`/metadata/số-từ giữ nguyên tuyệt đối 7/7, `validate_sidecar`
  sạch. Còn **20 unit sót ký tự VNI** — mảnh chữ PDF trích ra đã vỡ sẵn (dấu bị tách khỏi
  nguyên âm bởi xuống dòng), không bảng chuyển nào cứu được.
- **Bài học từ v0.15.0 — dữ liệu thật bác hai quy tắc "hiển nhiên đúng", cả hai đều bị
  chặn ở dry-run:** (a) "nguyên âm + dấu" KHÔNG phải bằng chứng VNI — `oà`/`oá` là tiếng
  Việt Unicode bình thường, quy tắc đó biến `Toà án`→`Tồ án`, `hoàn thiện`→`hồn thiện`,
  `Hoàng`→`Hồng` trên 4 tài liệu; (b) ký tự `ö ä ü ñ` cũng KHÔNG phải bằng chứng — kho có
  trích dẫn tiếng Đức/Tây Ban Nha, quy tắc đó biến `öffentliches`→`ưffentliches`,
  `Acuña`→`Acuđa`. Bằng chứng chốt: **dấu riêng của VNI đứng NGAY SAU nguyên âm**. Đây là
  lý do mọi công cụ ghi-đè sidecar phải mặc định DRY-RUN.
- **Dấu tiếng Việt bị TÁCH RỜI — ĐÃ SỬA (v0.16.0).** Lưu là `i` + dấu sắc tổ hợp thay vì
  `í`: nhìn y hệt trên màn hình, nhưng không truy vấn nào khớp được. Đã chuẩn hóa NFC cho
  **26 tài liệu / 2.381 unit** ở Prod. Nặng nhất là các bộ luật —
  `3. HỢP NHẤT_BLHS 2015…` 940/1674 unit, `0. VBHN BLHS 2015` 938/1627,
  `8. TỌA ĐÀM TƯ PHÁP NGƯỜI CTN` 103/1157 — nên đây là món cải thiện tra cứu lớn nhất
  trong cả loạt. Kiểm mẫu xác nhận thay đổi **thuần NFC** (`NFC(cũ) == mới`, đổi do VNI = 0);
  verify 26/26 giữ nguyên `page`/`bbox`/`label`/metadata/số-từ.
- **Lỗ hổng v0.15.0 đã vá:** bản đó chỉ cắm chuẩn hóa ở nhánh `.doc`/`.ppt`, mà 26 tài
  liệu dính lỗi gồm **12 pdf, 8 pptx, 6 docx** — tức phần lớn vẫn lọt, và tài liệu thêm
  mới cũng sẽ lọt. v0.16.0 chuyển thành một lượt chạy sau mọi nhánh reader. Bài học: cắm
  bản vá vào đúng cái nhánh nơi mình *tình cờ tìm thấy* lỗi thì bỏ sót mọi đường vào khác.
- **OCR — ĐÃ ĐÓNG (đo 05/09 → spike 03/10 → v0.20.0 chạy thật 04/10).** Lịch sử: con số cũ
  "1/178 (~0,6%)" lỗi thời (đo trước v0.12.0, trước khi có ảnh→PDF); đo lại 05/09 theo tiêu
  chí *mọi unit mang `IMAGE_PAGE_MARKER`* ra QA 13 tài liệu / 844 trang, Prod 12 tài liệu /
  680 trang, Prod 5/12 tài liệu ảnh từng được mở (Luật SĐ BLHS 2025 đọc tới 38/48). Spike
  `Docs/spikes/2026-10-03-ocr-scope-and-engine.md` đo thật thay cho ước lượng "1–3 s/trang,
  12–35 phút": Tesseract `vie` best **1,7–3,1 s/trang**, cả tồn Prod **~25 phút** một tiến
  trình; PaddleOCR loại (từ điển thiếu chữ Việt). Kết quả: **cả hai kho đã OCR xong** — QA
  841/844, Prod 677/680 trang ra chữ (chi tiết ở mục v0.20.0 phía trên); tài liệu ảnh mới
  được OCR tự động sau bước nhập.

### 8.3 Nguyên tắc chung

- Backlog cũ (M10 folder-level, breadcrumb, nav chữ-bên-icon) đã **giải quyết xong** (M10 +
  breadcrumb đã làm; nav = won't-do). **Không còn backlog feature Phase 1 mở.** Nguyên tắc giữ
  nguyên: không mở beat mới cho tới khi có vấn đề quan sát được từ người dùng thật — không suy
  diễn nhu cầu. (Các beat v1.20→v1.25 vừa qua đều xuất phát từ feedback thật của Gú khi dùng.)
