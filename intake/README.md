# 레이어의원 · 다국어 문진표 (LAYER CLINIC Intake Form)

레이어의원(Layer Clinic) 외국인 환자용 모바일 문진표입니다.
QR 코드를 찍으면 열리며, 작성된 내용은 구글 스프레드시트에 기록되고 `layerclinickorea@gmail.com`으로 정리된 이메일이 발송됩니다.

- 배포 주소: https://leejoeun11.github.io/layer-clinic-pay/intake/
- 지원 언어: English(기본) · 한국어 · 日本語 · 中文(简体) · 中文(繁體)
- 문진 항목: 이름, 생년월일, 연락처, WhatsApp, 방문 경로, 01 고민 부위, 02 최근 6개월 시술, 03 복용 중인 약, 04 알레르기/특이사항
- 전송처: Google Apps Script 웹 앱 (`doPost`) → Google Sheets 기록 + Gmail(`layerclinickorea@gmail.com`) 발송
