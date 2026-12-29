# 💌 New Year Love Card Website Template (เว็บการ์ดบอกรักปีใหม่) ไทย & English

เทมเพลตเว็บไซต์การ์ดบอกรักสำหรับคนมีคู่ พร้อมหน้าซองจดหมายก่อนเข้าเว็บ ปุ่ม "ไม่เปิด" วิ่งหนีเมาส์ 120 FPS+ เพลงประกอบพร้อมแผ่นเสียงไวนิลหมุนได้ และแกลเลอรีรูปคู่/รูปเดี่ยวที่กดดูขยายเต็มจอได้

---

## 🇹🇭 คู่มือการใช้งาน (ภาษาไทย)

### 1. ไฟล์ `index.html` ต้องใส่อะไรบ้าง?
เปิดไฟล์ `index.html` ด้วย Notepad หรือ VS Code แล้วแทนที่ข้อความในเครื่องหมาย `[ ... ]` ทั้งหมด:
* `[ใส่ชื่อแฟนของคุณ]` — ชื่อแท็บด้านบนเว็บและหัวข้อหลัก
* `[ใส่หัวข้อหน้าซอง ...]` / `[ใส่คำถามหน้าซอง ...]` — ข้อความบนซองจดหมายก่อนกดเข้าเว็บ
* `[ใส่หัวข้อกล่องแรก ...]` / `[ใส่ข้อความบอกรัก ...]` — ข้อความอวยพรและความรู้สึก
* `[ใส่คำสัญญาข้อที่ 1]` ถึง `4` — คำสัญญาสำหรับปีใหม่ (เพิ่ม/ลบแท็ก `<li>...</li>` ได้ตามต้องการ)
* `[ใส่รูปคู่หลัก.png]` — ชื่อไฟล์รูปหลักฝั่งซ้ายบนหน้าเว็บ (กดเพื่อเปิดแกลเลอรีรูปคู่)
* `[ใส่รูปเดี่ยวหลัก.jpg]` — ชื่อไฟล์รูปหลักฝั่งขวาบนหน้าเว็บ (กดเพื่อเปิดแกลเลอรีรูปเดี่ยว)
* `[ใส่ไฟล์เพลง.mp3]` — ชื่อไฟล์เพลงประกอบ
* `[ใส่รูปปกเพลง.png]` — ชื่อไฟล์รูปปกอัลบั้มที่จะแสดงข้างแผ่นเสียงไวนิล
* `couplePhotos` (ด้านล่างใน `<script>`) — ใส่รายชื่อไฟล์รูปคู่ทั้งหมด เช่น `"K1.jpg", "K2.jpg"` (เพิ่มได้ไม่จำกัด)
* `soloPhotos` (ด้านล่างใน `<script>`) — ใส่รายชื่อไฟล์รูปเดี่ยวทั้งหมด เช่น `"D1.jpg", "D2.jpg"` (เพิ่มได้ไม่จำกัด)

### 2. ไฟล์ `style.css` ต้องใส่อะไรบ้าง?
เปิดไฟล์ `style.css` แล้วแก้แค่จุดเดียวด้านบนสุด (บรรทัดที่ 6):
* `[ใส่รูปพื้นหลัง.jpg]` — เปลี่ยนเป็นชื่อไฟล์รูปพื้นหลังของคุณ (เช่น `bg_newyear.jpg`)

### 3. เพลงใส่แบบไหน?
* ใช้ไฟล์นามสกุล **`.mp3`** เท่านั้น
* วางไฟล์เพลงไว้ในโฟลเดอร์เดียวกับ `index.html` และตั้งชื่อภาษาอังกฤษง่าย ๆ ไม่มีเว้นวรรค เช่น `my_song.mp3`
* ปรับความดังได้ใน `index.html` ที่บรรทัด `const MUSIC_VOLUME = 0.15;` (`0.15` = 15%, `0.5` = 50%, `1.0` = 100%)
* *หมายเหตุ:* เพลงจะเริ่มเล่นอัตโนมัติเมื่อกดปุ่ม **"เปิด"** ที่หน้าซองจดหมาย (และกดแผ่นเสียงมุมขวาล่างเพื่อเปิด/ปิดได้ตลอด)

### 4. รูปภาพที่ใส่มีแบบไหนบ้าง?
วางรูปทั้งหมดไว้ใน **โฟลเดอร์เดียวกับ `index.html`** โดยแนะนำให้ตั้งชื่อภาษาอังกฤษและระวัง **ตัวพิมพ์เล็ก/ตัวพิมพ์ใหญ่** ให้ตรงกับโค้ดเป๊ะ ๆ (สำคัญมากเมื่ออัปขึ้น GitHub Pages):
1. **รูปพื้นหลัง (`bg.jpg` หรือ `.png`):** แนะนำภาพแนวนอน ความละเอียดสูง (1920x1080)
2. **รูปหลักซ้าย-ขวา (`A.png`, `B.jpg`):** แนะนำใช้รูป **PNG แบบไดคัทพื้นหลังโปร่งใส** จะลอยสวยกลืนกับฉากหลังที่สุด
3. **รูปปกเพลง (`C.png` หรือ `.jpg`):** แนะนำภาพสี่เหลี่ยมจัตุรัส (1:1)
4. **รูปคู่ในแกลเลอรี (`couplePhotos`):** รองรับ `.jpg` / `.png` แสดงเป็นตาราง 3 คอลัมน์ กดดูรูปเต็มจอได้
5. **รูปเดี่ยวในแกลเลอรี (`soloPhotos`):** รองรับ `.jpg` / `.png` แสดงเป็นตาราง 3 คอลัมน์ กดดูรูปเต็มจอได้

### 5. วิธีนำขึ้นเว็บฟรีด้วย GitHub Pages
1. สร้าง Repository ใหม่บน GitHub (ตั้งเป็น **Public**)
2. อัปโหลดไฟล์ทั้งหมด (`index.html`, `style.css`, ไฟล์เพลง และรูปภาพทั้งหมด) ขึ้นไป
3. ไปที่ **Settings → Pages**
4. ตรงหัวข้อ **Branch** เลือก `main` (โฟลเดอร์ `/ (root)`) แล้วกด **Save**
5. รอ 1–2 นาที จะได้ลิงก์เว็บสำหรับส่งให้แฟนทันที!

---

## 🇬🇧 Setup Guide (English)

### 1. What to edit in `index.html`
Open `index.html` with VS Code or Notepad and replace all `[ ... ]` placeholders:
* `[ใส่ชื่อแฟนของคุณ]` — Your partner's name (shown in the browser tab and main heading)
* `[ใส่หัวข้อหน้าซอง ...]` / `[ใส่คำถามหน้าซอง ...]` — Title and subtitle on the envelope screen
* `[ใส่หัวข้อกล่องแรก ...]` / `[ใส่ข้อความบอกรัก ...]` — Your love letter message
* `[ใส่คำสัญญาข้อที่ 1]` – `4` — Your New Year promises (add or remove `<li>...</li>` items freely)
* `[ใส่รูปคู่หลัก.png]` — Main left photo (click to open the couple gallery)
* `[ใส่รูปเดี่ยวหลัก.jpg]` — Main right photo (click to open the solo gallery)
* `[ใส่ไฟล์เพลง.mp3]` — Your background music filename
* `[ใส่รูปปกเพลง.png]` — Album cover image displayed next to the spinning vinyl disc
* `couplePhotos` (inside `<script>`) — List all filenames for the couple gallery (e.g., `"K1.jpg", "K2.jpg"`)
* `soloPhotos` (inside `<script>`) — List all filenames for the solo gallery (e.g., `"D1.jpg", "D2.jpg"`)

### 2. What to edit in `style.css`
Open `style.css` and change only one line at the very top:
* `[ใส่รูปพื้นหลัง.jpg]` — Replace with your background image filename (e.g., `bg_newyear.jpg`)

### 3. Music Requirements
* Use **`.mp3`** format.
* Place the audio file in the same folder as `index.html` and avoid spaces in the filename (e.g., `love_song.mp3`).
* Adjust the volume inside `index.html` at `const MUSIC_VOLUME = 0.15;` (`0.15` = 15%, `0.5` = 50%, `1.0` = 100%).
* Music automatically starts when the **"เปิด" (Open)** button is clicked, and can be toggled via the spinning vinyl button at the bottom right.

### 4. Image Types & Recommendations
Place all images in the **same root folder as `index.html`**. Match **exact filenames and capitalization** (GitHub Pages is case-sensitive):
1. **Background Image (`.jpg` / `.png`):** Landscape orientation recommended (e.g., 1920x1080).
2. **Main Left & Right Photos:** Transparent background **`.png`** cutouts look best floating on the card.
3. **Album Cover (`.jpg` / `.png`):** Square (1:1) aspect ratio recommended.
4. **Couple & Solo Gallery Photos:** `.jpg` or `.png` files. Displayed in a 3-column grid with a pink-gold themed scrollbar and full-screen Lightbox preview on click.

### 5. How to Host for Free on GitHub Pages
1. Create a new **Public** repository on GitHub.
2. Upload `index.html`, `style.css`, your `.mp3` file, and all image files.
3. Go to **Settings → Pages**.
4. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
5. Wait 1–2 minutes for your live link to appear and share it with your partner!