# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (CNTTK23C)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu
- **NEED:** Milestone (vd: `Phase 1 - MVP`)
- **FEAT:** Label `feature` + Epic issue
- **UC:** Issue với label `use-case`
- **SUPL:** Issue với label `non-functional`

## Trạng thái trên Kanban Board
| Cột | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có acceptance criteria |
| In Development | Developer đang code |
| In Review | QA đang test / PR đang review |
| Done | Đã hoàn thành, đã merge |

## Traceability
- Mỗi UC issue liên kết đến FEAT và NEED tương ứng.
- Mỗi Epic FEAT chứa Task List trỏ đến các UC con.
- Mỗi PR phải mention ít nhất 1 issue (vd: `Closes #1`).

## Liên kết nhanh
- [Kanban Board](https://github.com/vanthai02032006/tms-requirements/projects/1)
- [Issue Templates](https://github.com/vanthai02032006/tms-requirements/issues/new/choose)
