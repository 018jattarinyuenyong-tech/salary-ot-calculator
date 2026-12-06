Salary & OT Calculator V6.3.6
Update: no break deduction on normal days + holiday-only break deduction + OT meal allowance

Payroll rules:
1) Normal workday, both morning and night shifts: enter recorded OT duration as payable OT. Do not deduct any break from normal-day OT. Example: recorded 4.0 hours -> net OT 4.0 hours.
3) Holiday, night shift: enter elapsed clock hours from shift start. Deduct the 0.5-hour break from X1 only; do not deduct it again from X3. X3 remains actual OT after 01:30.
4) Holiday, morning shift: retain the previous rule: deduct 1 hour from X1; X3 after 17:00 remains unchanged.
5) OT meal allowance requires at least 2 hours: on normal days use recorded OT hours for both shifts; on holidays only X3 counts as OT for the threshold.
6) Environment allowance and actual-workday count require a non-Off day with “ทำงานจริงในวันนี้?” = Yes.
7) Landing page remains the entry point; “เปิดโปรแกรม”, conditional install button and QR code are retained.

Examples:
- Normal night shift: recorded OT 4.0h -> payable OT 4.0h; meal allowance qualifies.
- Holiday night shift: elapsed 17:00-05:00 = 12.0h -> X1 8.0h, X3 3.5h.
- Holiday night shift: elapsed 17:00-05:30 = 12.5h -> X1 8.0h, X3 4.0h; meal allowance qualifies.

Validation: JavaScript syntax and archive integrity checked; embedded calculation tests updated. Not live-tested on GitHub Pages or physical Android/iOS browsers.

Deployment: extract all ZIP contents and upload/replace matching files in the existing GitHub Pages repository root. Do not upload the ZIP itself. Keep index.html as landing page and app.html as calculator.


อัปเดต V6.3.6: วันปกติทั้งกะเช้าและกะดึกไม่หักพักเบรกจาก OT อีกต่อไป ส่วนวันหยุดยังหักพักจาก X1 เท่านั้น (กะเช้า 1 ชั่วโมง, กะดึก 0.5 ชั่วโมง) และไม่หัก X3 ซ้ำ ค่าอาหาร OT ใช้เกณฑ์อย่างน้อย 2 ชั่วโมงตามกฎเดิม


V6.3.6 Install Version Fix: manifest name/short_name and cache-busted manifest URL updated to V6.3.6. Payroll logic remains as in V6.3.5.
