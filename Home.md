Welcome to the learn-claude-code wiki!


Hướng dẫn xây dựng AI coding agent như Claude Code từ 0 → hoàn chỉnh 🔥 trong 12 bài thực hành chi tiết
Dự án Learn-Claude-Code là một repository giáo dục giúp developer tự xây một AI coding agent giống Claude Code từ đầu, chỉ với vài trăm dòng Python.  ￼
Ý tưởng khá thú vị:
thay vì chỉ dùng AI coding tools → học cách build chúng.
Repo được thiết kế như một tutorial tiến hóa qua 5 phiên bản agent:
• v0 (~50 dòng) → agent cực nhỏ với 1 bash tool
• v1 (~200 dòng) → agent cơ bản với read / write / edit
• v2 (~300 dòng) → thêm todo planning
• v3 (~450 dòng) → thêm sub-agents
• v4 (~550 dòng) → thêm skills system.  ￼
Core idea của coding agents rất đơn giản:
LLM → gọi tool → nhận kết quả → tiếp tục cho đến khi xong task.  ￼
Các khái niệm chính trong repo
• Model as Agent – LLM đóng vai trò agent
• Structured Planning – quản lý task bằng todo system
• Sub-agents – chia nhỏ nhiệm vụ phức tạp
• Skills – thêm domain knowledge cho agent.  ￼
Repo tương thích với nhiều tool agent phổ biến như:
• Claude Code
• Cursor
• Kode CLI
• các agent theo Agent Skills Spec.  ￼
Use cases
• học cách build AI coding agents
• hiểu kiến trúc của các tool như Cursor / Claude Code
• prototype agent systems nhanh
• nghiên cứu agent architecture.
Nói đơn giản:
một repo giúp “mổ xẻ” cách AI coding agents thực sự hoạt động.