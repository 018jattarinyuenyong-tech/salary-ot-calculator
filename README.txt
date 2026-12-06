Salary & OT Calculator V6.3.4
Update: consistent night-shift break handling + OT meal allowance + actual-workday environment allowance

Payroll rules:
1) Normal workday, night shift: enter the full recorded OT duration. Deduct 0.5 hour from payable OT. Example: recorded 4.0 hours -> net OT 3.5 hours.
2) Normal workday, morning shift: OT after 17:00 is not reduced by the night-shift 0.5-hour break.
3) Holiday, night shift: enter elapsed clock hours from shift start. Deduct the 0.5-hour break from X1 only; do not deduct it again from X3. X3 remains actual OT after 01:30.
4) Holiday, morning shift: retain the previous rule: deduct 1 hour from X1; X3 after 17:00 remains unchanged.
5) OT meal allowance checks recorded hours before break deduction: morning >= 3 hours; night >= 4 hours. For holiday entries, only X3 counts as OT for the threshold.
6) Environment allowance and actual-workday count require a non-Off day with “ทำงานจริงในวันนี้?” = Yes.
7) Landing page remains the entry point; “เปิดโปรแกรม”, conditional install button and QR code are retained.

Examples:
- Normal night shift: recorded OT 4.0h -> net OT 3.5h; meal allowance qualifies (4.0h recorded).
- Holiday night shift: elapsed 17:00-05:00 = 12.0h -> X1 8.0h, X3 3.5h.
- Holiday night shift: elapsed 17:00-05:30 = 12.5h -> X1 8.0h, X3 4.0h; meal allowance qualifies.

Validation: JavaScript syntax and archive integrity checked; embedded calculation tests updated. Not live-tested on GitHub Pages or physical Android/iOS browsers.

Deployment: extract all ZIP contents and upload/replace matching files in the existing GitHub Pages repository root. Do not upload the ZIP itself. Keep index.html as landing page and app.html as calculator.


อัปเดต V6.3.4: ค่าอาหาร OT ใช้เกณฑ์บันทึก OT ตั้งแต่ 2 ชั่วโมงขึ้นไปทั้งกะเช้าและกะดึก โดยวันปกติตรวจชั่วโมงก่อนหักพัก และวันหยุดตรวจจากชั่วโมง X3 เท่านั้น
