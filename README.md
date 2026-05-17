# Webnovel Longrun AIGen

[![License](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-purple.svg)](https://claude.ai/claude-code)

Hệ thống hỗ trợ sáng tác webnovel dài kỳ bằng AI, tập trung vào trí nhớ dài hạn,
kiểm soát mâu thuẫn, quản lý dàn ý, phục bút, nhân vật, nhịp truyện và trạng thái
vận hành của từng bộ truyện.

Tài liệu public này mô tả kiến trúc và cách vận hành tổng quát của hệ thống.
Khi triển khai thực tế, nên tách kho công cụ khỏi các dự án truyện để tránh
trộn code, bản thảo, dữ liệu runtime và cấu hình riêng.

![Webnovel Longrun AIGen architecture](docs/assets/system-architecture.svg)

## Dùng để làm gì?

- Khởi tạo một dự án truyện có dàn ý, thiết lập, trạng thái runtime và template cấu hình.
- Lập kế hoạch quyển/chương trước khi viết.
- Viết chương theo brief có context, RAG, memory và ràng buộc nhất quán.
- Review chương theo nhiều chiều: điểm sướng, pacing, continuity, OOC, hook, logic thiết lập.
- Ghi nhận sự kiện sau chương bằng commit chain để cập nhật state, index, summary và memory.
- Quan sát trạng thái dự án bằng dashboard chỉ đọc.

## Kiến trúc tổng quan

```mermaid
flowchart TB
    User["Người viết / AI phiên làm việc"] --> Skills["Skills<br/>init · plan · write · review · query · learn · dashboard"]

    Skills --> ContextAgent["Context Agent<br/>đọc dàn ý, contract, memory, RAG"]
    Skills --> DataAgent["Data Agent<br/>trích xuất sự kiện, entity, summary"]
    Skills --> Reviewer["Reviewer<br/>kiểm tra chất lượng và nhất quán"]

    ContextAgent --> StorySystem[".story-system/<br/>MASTER · volumes · chapters · reviews · commits · events"]
    DataAgent --> StorySystem
    Reviewer --> StorySystem

    StorySystem --> Projections[".webnovel/<br/>state.json · index.db · summaries · memory_scratchpad.json"]
    Projections --> RAG["RAG / Query Router<br/>vector · BM25 · hybrid · graph_hybrid"]
    Projections --> Dashboard["Dashboard chỉ đọc"]
    RAG --> ContextAgent
```

## Luồng viết một chương

```mermaid
sequenceDiagram
    participant U as Người viết
    participant S as Skill write
    participant C as Context Agent
    participant R as Reviewer
    participant D as Data Agent
    participant SS as Story System
    participant W as .webnovel read-model

    U->>S: /webnovel-write N
    S->>SS: đọc contract chương, volume, review plan
    S->>C: tạo brief sáng tác
    C->>W: truy xuất state, index, summary, memory
    W-->>C: context liên quan
    C-->>S: writing brief
    S->>S: soạn chính văn chương N
    S->>R: review đa chiều
    R-->>S: vấn đề cần sửa / polish
    S->>D: trích xuất accepted artifacts
    D->>SS: ghi CHAPTER_COMMIT và events
    SS->>W: projection writers cập nhật read-model
```

## Nguồn sự thật dữ liệu

| Thành phần | Vai trò |
| --- | --- |
| `.story-system/MASTER_SETTING.json` | Thiết lập tổng thể của truyện |
| `.story-system/volumes/` | Contract cấp quyển |
| `.story-system/chapters/` | Contract cấp chương |
| `.story-system/reviews/` | Kế hoạch và kết quả review |
| `.story-system/commits/` | Accepted `CHAPTER_COMMIT` sau khi viết |
| `.story-system/events/` | Event audit chain |
| `.webnovel/state.json` | Read-model trạng thái nhanh |
| `.webnovel/index.db` | SQLite index cho chương, entity, quan hệ, sự kiện |
| `.webnovel/summaries/` | Tóm tắt chương |
| `.webnovel/memory_scratchpad.json` | Long-term memory của dự án |

Quy ước vận hành: `.story-system/` là nguồn sự thật chính; `.webnovel/*` là
projection/read-model để truy vấn nhanh, hiển thị dashboard và hỗ trợ RAG.

## Lệnh chính trong Claude Code

| Lệnh | Mục đích |
| --- | --- |
| `/webnovel-init` | Khởi tạo dự án truyện, template thiết lập, `.env.example`, `.webnovel` |
| `/webnovel-plan 1` | Lập kế hoạch quyển và dàn ý chương |
| `/webnovel-write 12` | Viết chương theo context, review, polish và commit dữ liệu |
| `/webnovel-review 1-5` | Review một chương hoặc một dải chương |
| `/webnovel-query keyword` | Truy vấn nhân vật, phục bút, trạng thái, nhịp truyện |
| `/webnovel-learn "ghi chú"` | Lưu mẫu viết hoặc kinh nghiệm vào memory dự án |
| `/webnovel-dashboard` | Mở dashboard chỉ đọc |

## CLI vận hành

Mọi lệnh CLI đi qua entrypoint:

```bash
python -X utf8 "<CLAUDE_PLUGIN_ROOT>/scripts/webnovel.py" --project-root "<PROJECT_ROOT>" <subcommand> [args]
```

Các lệnh thường dùng:

```bash
# Kiểm tra môi trường và runtime
python -X utf8 "<CLAUDE_PLUGIN_ROOT>/scripts/webnovel.py" --project-root "<PROJECT_ROOT>" preflight --format json

# Tạo contract Story System
python -X utf8 "<CLAUDE_PLUGIN_ROOT>/scripts/webnovel.py" --project-root "<PROJECT_ROOT>" story-system "the-loai" --persist

# Tạo runtime contract cho chương
python -X utf8 "<CLAUDE_PLUGIN_ROOT>/scripts/webnovel.py" --project-root "<PROJECT_ROOT>" story-system "the-loai" --chapter 12 --emit-runtime-contracts

# Kiểm tra event chain
python -X utf8 "<CLAUDE_PLUGIN_ROOT>/scripts/webnovel.py" --project-root "<PROJECT_ROOT>" story-events --health

# Xem thống kê memory
python -X utf8 "<CLAUDE_PLUGIN_ROOT>/scripts/webnovel.py" --project-root "<PROJECT_ROOT>" memory stats
```

## Cấu trúc một dự án truyện

Sơ đồ dưới dùng nhãn tiếng Việt để dễ đọc. Nếu runtime hoặc template hiện tại
đã sinh tên thư mục khác, không cần đổi tên dữ liệu dự án đã có.

```text
project-root/
├── .env                         # cấu hình riêng, không commit
├── .env.example                 # mẫu cấu hình có thể commit
├── .webnovel/                   # read-model và runtime data
│   ├── state.json
│   ├── index.db
│   ├── vectors.db
│   ├── summaries/
│   ├── memory_scratchpad.json
│   ├── backups/
│   └── archive/
├── .story-system/               # nguồn sự thật contract-driven
│   ├── MASTER_SETTING.json
│   ├── volumes/
│   ├── chapters/
│   ├── reviews/
│   ├── commits/
│   └── events/
├── chinh-van/                   # chương chính văn
├── dan-y/                       # tổng cương và dàn ý quyển
├── thiet-lap/                   # thế giới quan, nhân vật, hệ thống sức mạnh
└── bao-cao-review/              # báo cáo review
```

## Cấu hình `.env`

`.env` dùng để giữ API key và cấu hình riêng của từng dự án. File này phải ở
local và không commit. Chỉ commit `.env.example`.

```bash
EMBED_BASE_URL=https://api-inference.modelscope.cn/v1
EMBED_MODEL=Qwen/Qwen3-Embedding-8B
EMBED_API_KEY=

RERANK_BASE_URL=https://api.jina.ai/v1
RERANK_MODEL=jina-reranker-v3
RERANK_API_KEY=
```

Thứ tự ưu tiên khi đọc cấu hình:

1. Biến môi trường của process.
2. `.env` trong thư mục dự án truyện.
3. `.env` cấp người dùng nếu được cấu hình.

## Quy ước lưu trữ dự án

Nên tách repo công cụ và repo/thư mục truyện:

```text
D:\MyProject\webnovel-longrun-aigen      # kho công cụ
D:\MyProject\novels\truyen-a             # dự án truyện A
D:\MyProject\novels\truyen-b             # dự án truyện B
```

Lợi ích:

- Không trộn code công cụ với bản thảo truyện.
- Mỗi truyện có `.env`, `.webnovel`, `.story-system` và lịch sử git riêng.
- Dễ backup, rollback, archive từng bộ truyện.
- Giảm rủi ro commit nhầm API key hoặc bản thảo riêng tư.

## Cách đọc tài liệu này

- Bắt đầu từ sơ đồ tổng quan để nắm các tầng chính.
- Đọc phần "Nguồn sự thật dữ liệu" để hiểu `.story-system` và `.webnovel`.
- Đọc phần "Luồng viết một chương" để hiểu vòng lặp vận hành.
- Dùng phần "Quy ước lưu trữ dự án" khi muốn tổ chức nhiều bộ truyện riêng.

## Lời cảm ơn

Cảm ơn `oh-story-claudecode` đã cung cấp tham khảo về quy trình tách truyện.

## Giấy phép

Dự án sử dụng giấy phép `GPL v3`; xem chi tiết tại [LICENSE](LICENSE).
