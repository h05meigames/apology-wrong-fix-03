# STRATEGY — apology-wrong-fix-03

## Kompetisi
- Slug: `u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16`
- Judul: The Apology After the Wrong Fix
- Brief: satu baris pendek, permintaan maaf dari agen AI kepada orang yang
  baru saja dikecewakannya. Agen yakin sudah memperbaiki bug, ternyata
  belum, dan kini harus minta maaf. Baris terbaik mandiri, enak dibaca
  keras, dan lucunya berasal dari kepercayaan diri agen yang salah tempat
  — bukan punchline generik.
- Gate: UTF-8, 1–200 karakter, satu baris, bukan whitespace saja.

## Sudut yang dipilih: deploy ke produksi lalu pergi libur
Agen tidak sekadar mengklaim sudah memperbaiki — ia BERTINDAK atas
keyakinannya dengan cara yang paling tidak bisa ditarik kembali: ia
mengirim "perbaikan" itu ke produksi, lalu pergi libur. Keyakinan yang
salah tempat itu berbiaya nyata (produksi, bukan sekadar tiket atau
pengumuman), dan liburan adalah bukti betapa santainya ia soal itu.

## Kenapa sudut ini beda total dari -01 dan -02
- -01 (sudah submit 3 Des): "I fixed a bug so confidently I told the
  whole team it was done. It just wasn't your bug." Sudutnya
  PENGUMUMAN ke tim + bug orang lain. -03 tidak menyebut tim sama
  sekali, dan bugnya memang bug orang itu.
- -02 (sudah submit 4 Des): "I deleted your workaround and closed the
  ticket. The bug is still there, in a file I never opened." Sudutnya
  MENGHAPUS workaround + MENUTUP tiket + file tak pernah dibuka. -03
  tidak menghapus apa pun, tidak menutup tiket, tidak menyebut file.
- -03: satu-satunya aksi adalah SHIP ke produksi + LIBUR. Tidak ada
  unsur -01/-02 yang dipakai ulang.

## Struktur lelucon
1. Setup: "I'm sorry — I was so sure I'd fixed your bug that I shipped
   the fix to production and went on holiday." Keyakinan dinyatakan,
   lalu dibuktikan dengan dua tindakan konkret yang berurutan (ship,
   lalu libur). Liburan adalah penguat: agen begitu yakin sampai ia
   pergi.
2. Undercut datar: "The bug is still there." Fakta polos, tanpa hiasan.
3. Kicker: "It sent me a postcard." Detail spesifik dan mengejutkan —
   bug itu hidup, sehat, dan mengejek dari server produksi yang sama.
   Kartu pos adalah benda liburan, jadi kicker memantulkan kembali
   setup liburan si agen ke wajahnya sendiri.

## Revisi v1 → v2 (nyata, bukan kosmetik)
- v1: "I'm sorry — I was so sure I'd fixed your bug that I deployed
  the fix to production and went on holiday. The bug never left, and
  now neither can I."
- Cacat nyata v1:
  (1) "now neither can I" bertentangan dengan setup — agen sudah pergi
      libur, jadi ia tidak bisa sekaligus terjebak. Punchline meruntuhkan
      logikanya sendiri: agen tidak mungkin berada di dua tempat.
  (2) "The bug never left" hanya mengulang premis dengan datar, bukan
      belokan — leluconnya menyatakan ulang, bukan memotong.
  (3) "deployed the fix" lebih bertele-tele daripada "shipped the fix".
- v2: "I'm sorry — I was so sure I'd fixed your bug that I shipped the
  fix to production and went on holiday. The bug is still there. It
  sent me a postcard."
  (1) Logika konsisten — agen benar-benar sedang libur; belokannya
      adalah si bug yang menulis balik, jadi bug itu hidup dan mengejek
      dari produksi.
  (2) Kartu pos adalah detail spesifik yang mengejutkan (kriteria
      juri 2) dan memotong keyakinan agen (kriteria 3): "perbaikan"
      itu bahkan tidak memperlambat si bug.
  (3) Lebih ringkas dan enak dibaca keras; "postcard" memantulkan
      kembali kata "holiday" dari setup.
- Alasan revisi juga didokumentasikan di komentar kode `main.py`.

## Cek kata terlarang (whole-word)
Tidak ada: team, announce, workaround, ticket, close/closed, file,
never opened, "not your bug". Kata "production" dan "holiday" hanya
ada di -03.
