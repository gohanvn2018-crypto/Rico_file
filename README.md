# Rico_file
Ai
# Audio Quality Monitor

**Phiên bản mã nguồn: 0.3.0**

Ứng dụng web giám sát và đánh giá chất lượng âm thanh, phát triển bằng FastAPI, SQLite, Python DSP và HTML/CSS/JavaScript.

## Tính năng trong bản 0.3.0

- Giao diện web tiếng Việt tại `/`.
- Đăng nhập, bootstrap quản trị viên lần đầu, đăng xuất và đổi mật khẩu.
- Dashboard đọc số liệu từ API và SQLite.
- Tải lên WAV, MP3, FLAC và quản lý bản ghi.
- Tạo tác vụ phân tích nền; hiển thị kết quả RMS, Peak, Sample Rate, Duration, clipping, silence, noise-floor proxy.
- Hiển thị Waveform, Frequency Spectrum và Spectrogram từ dữ liệu DSP Backend.
- Đo Integrated Loudness mono/stereo theo ITU-R BS.1770-5 Annex 1.
- Ước lượng True Peak bằng bộ lọc FIR oversampling 4x theo ITU-R BS.1770-5 Annex 2.
- Lịch sử tác vụ và danh sách cảnh báo.
- Giám sát micro trình duyệt bằng Web Audio API + AudioWorklet, gửi PCM Float32 qua WebSocket.
- Lựa chọn lưu bản ghi WAV trong phiên micro.
- Xuất metrics CSV và mở trang in để lưu báo cáo PDF.
- SQLite + SQLAlchemy; dữ liệu âm thanh được lưu riêng trong `storage/`.

## Giới hạn đo lường

- Không tạo điểm chất lượng tổng hợp trong bản này.
- Noise-floor percentile chỉ là proxy, không phải SNR.
- Integrated Loudness được triển khai cho mono/stereo; đa kênh chưa có channel layout sẽ ở trạng thái unavailable.
- True Peak là phép ước lượng oversampling 4x; cần đối chiếu thêm với bộ test ITU-R BS.2217 và thiết bị đo tham chiếu trước khi dùng cho nghiệm thu phát sóng.
- THD không áp dụng tổng quát cho âm thanh hỗn hợp.
- Chỉ báo clipping theo mẫu không phát hiện mọi dạng méo analog/codec.
- dBFS không phải dB SPL đã hiệu chuẩn.

## Yêu cầu môi trường

- Windows 10/11, macOS hoặc Linux.
- Python 3.12 trở lên.
- FFmpeg + FFprobe trong PATH để hỗ trợ thêm codec, đặc biệt MP3 fallback.
- Visual Studio Code.
- Chrome, Edge hoặc trình duyệt hỗ trợ Web Audio API và AudioWorklet cho giám sát micro.

## Cài đặt trên Windows / VS Code

Mở thư mục gốc `audio_quality_system` trong VS Code, sau đó mở PowerShell Terminal:

```powershell
py -3.12 --version
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
Copy-Item .env.example .env
python -m pip install -r backend\requirements.txt
```

Nếu PowerShell không cho kích hoạt môi trường ảo, có thể gọi Python trực tiếp:

```powershell
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
```

Kiểm tra FFmpeg:

```powershell
ffmpeg -version
ffprobe -version
```

## Chạy ứng dụng

Từ thư mục gốc dự án:

```powershell
python -m uvicorn app.main:app --app-dir backend --reload --host 127.0.0.1 --port 8000
```

Mở ứng dụng chính:

- **Ứng dụng:** http://127.0.0.1:8000/
- API Docs: http://127.0.0.1:8000/docs
- Health Check: http://127.0.0.1:8000/health

Khi mở lần đầu, giao diện hướng dẫn tạo tài khoản quản trị. Việc bootstrap chỉ được phép một lần khi chưa có người dùng nào trong database.

## Giám sát micro

- Mở ứng dụng từ `http://127.0.0.1:8000/` hoặc HTTPS.
- Đăng nhập bằng tài khoản admin/operator.
- Chọn **Giám sát trực tiếp**.
- Cho phép trình duyệt truy cập micro.
- Bắt đầu và dừng phiên bằng các nút trên giao diện.
- Có thể bật tùy chọn lưu bản ghi WAV trước khi bắt đầu.

Trình duyệt gửi các gói PCM Float32 little-endian mono, theo sample rate thực tế của `AudioContext`. Không tự ý thay đổi định dạng hoặc sample rate của giao thức WebSocket.

## Kiểm thử

```powershell
Set-Location backend
python -m pytest -q
```

Các bài kiểm thử sử dụng cơ sở dữ liệu tạm và tín hiệu âm thanh tổng hợp; không sửa dữ liệu thật trong thư mục `storage/`.

Kiểm tra cú pháp JavaScript nếu đã cài Node.js:

```powershell
node --check ..\frontend\app.js
node --check ..\frontend\audio-worklet.js
```

## Cấu trúc dự án

```text
audio_quality_system/
├── backend/
│   ├── app/
│   │   ├── api/          # REST API và WebSocket
│   │   ├── dsp/          # Giải mã và phân tích tín hiệu
│   │   ├── services/     # Nghiệp vụ và tác vụ phân tích
│   │   ├── models.py     # SQLAlchemy models
│   │   ├── schemas.py    # Pydantic schemas
│   │   └── main.py       # FastAPI app + phục vụ frontend
│   ├── tests/
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   └── audio-worklet.js
├── docs/
├── storage/              # Tạo tự động khi chạy
├── .env.example
└── README.md
```

## Bảo mật

- Không chia sẻ mật khẩu hoặc access token.
- Không commit `.env`, database người dùng hoặc file âm thanh riêng tư.
- Token của giao diện được giữ trong sessionStorage và bị xóa khi đăng xuất.
- Đổi mật khẩu qua trang Cài đặt sẽ thu hồi các access token hiện tại; cần đăng nhập lại.
- Với triển khai ngoài localhost, phải cấu hình HTTPS, CORS, giới hạn upload, backup và chính sách lưu trữ phù hợp.

## Trạng thái triển khai

Bản 0.3.0 bổ sung Integrated Loudness mono/stereo theo ITU-R BS.1770-5 Annex 1 và True Peak ước lượng bằng bộ lọc FIR oversampling 4x theo Annex 2. Các phần còn cần hoàn thiện gồm kiểm định trên bộ mẫu ITU-R BS.2217 và máy đo tham chiếu, hỗ trợ channel layout đa kênh, hàng đợi tác vụ bền vững, quản lý nhiều thiết bị micro, triển khai production và kiểm thử trên nhiều thiết bị thực tế.
