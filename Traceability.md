# Traceability Matrix — TMS

Trang này ghi nhận các yêu cầu đã được nhập vào GitHub. Các liên kết trong cột được đối chiếu trực tiếp với issue; các yêu cầu chưa có nguồn nội dung từ Chương 2–4 chưa được tự tạo.

| NEED | FEAT | UC | SUPL | Trạng thái | Milestone hiện tại |
|---|---|---|---|---|---|
| [NEED-01 #3](https://github.com/luuducttyb/tms-requirements/issues/3) | [FEAT-01 #2](https://github.com/luuducttyb/tms-requirements/issues/2) | [UC-DK-01 #1](https://github.com/luuducttyb/tms-requirements/issues/1) | [SUPL-P-01 #4](https://github.com/luuducttyb/tms-requirements/issues/4) | Backlog | Baseline 1 — NEED-01 |

## Kiểm tra GAP

- UC có liên kết FEAT: 1/1.
- SUPL có liên kết UC: 1/1.
- GAP trong tập issue hiện có: 0 UC thiếu FEAT; 0 SUPL thiếu UC.
- Bộ dữ liệu đầy đủ 3 NEED, 8 FEAT, 10 UC và 5 SUPL trong case study chưa được nhập; cần đối chiếu tài liệu nguồn các Chương 2–4 trước khi bổ sung.

Workflow [Check Traceability](https://github.com/luuducttyb/tms-requirements/blob/main/.github/workflows/check-traceability.yml) chạy định kỳ để rà soát các liên kết UC → FEAT và SUPL → UC.