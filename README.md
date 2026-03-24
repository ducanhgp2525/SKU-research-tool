# SKU Research Pipeline Tool
## Hướng dẫn sử dụng

---

### Cấu trúc thư mục

```
sku-tool/
├── index.html              ← File tool chính (mở bằng trình duyệt)
├── README.md               ← File này
└── prompts/
    ├── b1_spy_sku.txt              ← Prompt Bước 1: Spy SKU
    ├── b2_selling_point.txt        ← Prompt Bước 2: Selling Point
    ├── b3_huong_research.txt       ← Prompt Bước 3: Hướng Research
    ├── b4_scan_sku.txt             ← Prompt Bước 4: Scan SKU
    └── b5_b8_scoring_to_scale.txt  ← Prompt Bước 5–8: Scoring → Scale
```

---

### Cách mở tool

**Cách 1 — Mở trực tiếp trên máy:**
1. Tải toàn bộ thư mục `sku-tool/` về máy
2. Mở file `index.html` bằng Chrome hoặc Edge
3. Tool chạy hoàn toàn offline, không cần server

**Cách 2 — Upload lên Google Drive:**
1. Upload toàn bộ thư mục lên Google Drive
2. Mở file `index.html` → chuột phải → "Open with" → Google Chrome
3. Chia sẻ link Google Drive cho team

**Cách 3 — Host trên GitHub Pages (public URL):**
1. Tạo GitHub repository mới
2. Upload toàn bộ file vào repo
3. Vào Settings → Pages → chọn branch main
4. GitHub tạo URL dạng: `https://username.github.io/sku-tool`
5. Chia sẻ URL cho team

---

### Tính năng chính

- **8 bước pipeline** đầy đủ từ Spy SKU đến Test & Scale
- **Prompt library tích hợp** — copy 1 click, tự điền context từ bước trước
- **Upload file & link** tại mỗi bước để lưu evidence
- **Scoring tự động** — kéo thanh slider, tổng điểm tự tính
- **Human checklist** tại mỗi bước với progress bar
- **Knowledge Base** — lưu lại mọi SKU đã research
- **Session management** — nhiều session độc lập, có history
- **Export/Import JSON** — backup và chia sẻ data giữa team
- **Auto-save** — data lưu vào localStorage, không mất khi đóng tab

---

### Cách chỉnh sửa prompt

Mở file `.txt` tương ứng trong thư mục `prompts/` bằng Notepad hoặc bất kỳ text editor nào.

Quy ước trong prompt:
- `[CHỮ HOA TRONG NGOẶC VUÔNG]` = phần cần điền thay thế
- Giữ nguyên cấu trúc, chỉ thay đổi nội dung trong `[...]`
- Có thể thêm/bớt câu hỏi theo nhu cầu team

**Lưu ý:** Các prompt trong file `.txt` là bản standalone để edit. Prompt hiển thị trong tool (file `index.html`) là bản tích hợp tự động điền context — hai bản có thể khác nhau đôi chút.

---

### Lưu trữ data

Tool dùng `localStorage` của trình duyệt để lưu data:
- Data lưu theo từng trình duyệt/máy tính
- Không đồng bộ tự động giữa các thành viên

**Để chia sẻ session với team:**
1. Nhấn **Export JSON** → tải file `.json` về
2. Gửi file `.json` cho team member
3. Team member nhấn **Import** → chọn file → data được nạp vào

---

### Yêu cầu kỹ thuật

- Trình duyệt: Chrome 90+, Edge 90+, Firefox 88+
- Không cần internet sau khi tải về (trừ font Google Fonts)
- Không cần cài đặt thêm gì

---

### Troubleshooting

**Tool không load được font đẹp:**
→ Cần kết nối internet lần đầu. Sau đó font được cache.

**Data bị mất:**
→ Xảy ra khi clear browser cache hoặc dùng incognito. Luôn Export JSON trước khi clear cache.

**Tool chạy chậm khi có nhiều SKU:**
→ Bình thường với >50 SKU trong Knowledge Base. Có thể export và clear KB nếu cần.

---

*Version 1.0 — SKU Research Pipeline Tool*
