# SPEC-001 ตัวตรวจบัตรของบริการหลังบ้าน

เกณฑ์รับงานของสิ่งที่ใช้อยู่จริง เขียนย้อนหลัง 2026-12-31 จาก `PRODUCT.md` และการทดสอบที่มี ไม่ได้เพิ่มความต้องการใหม่

โมดูล Python ที่บริการคัดลอกไปใช้ ไม่มีเซิร์ฟเวอร์ของตัวเอง

## เกณฑ์รับงาน (acceptance criteria)

| ข้อ | ต้องเป็นจริง | พิสูจน์ด้วย |
|---|---|---|
| AC-01 | ตรวจลายเซ็น ผู้ออก ผู้รับ และวิธีเข้ารหัส | `tests/test_auth.py`: "test_signature_issuer_audience_and_algorithm" |
| AC-02 | ต้องมีข้อมูลในบัตรครบทุกช่อง | `tests/test_auth.py`: "test_all_claims_required" |
| AC-03 | ตรวจเจ้าของและสิทธิ์ | `tests/test_auth.py`: "test_owner_and_scope_authorization" |
| AC-04 | ตั้งค่าไม่ครบต้องไม่ให้ผ่าน | `tests/test_auth.py`: "test_missing_or_invalid_configuration_fails_closed" |
| AC-05 | เปลี่ยนกุญแจแล้วลายเซ็นเก่าใช้ไม่ได้ | `tests/test_auth.py`: "test_key_rotation_rejects_previous_signature" |
| AC-06 | บัตรคงที่ใช้ได้เฉพาะตอนพัฒนา | `tests/test_check_read_auth.py`: "test_static_token_is_ignored_outside_development" |
| AC-07 | ฐานข้อมูลล่มแล้วบอกว่าไม่พร้อม โดยไม่เผยข้อผิดพลาด | `tests/test_readiness.py`: "test_store_failure_is_not_ready_and_hides_error" |

## นอกขอบเขต

การออกบัตร ซึ่งเป็นงานของ platform-identity
