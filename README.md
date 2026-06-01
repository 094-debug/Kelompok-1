# Kelompok-1
Deskripsi project:
Reno Adventure bercerita tentang Reno dan Percy yang melakukan perjalanan melewati beberapa area, yaitu Grassland, Tropics, Autumn Forest, dan Winter World. Monster mulai mengganggu jalur perjalanan sehingga rute antar wilayah menjadi tidak aman. Pemain harus mengendalikan karakter, mengumpulkan coin, mengalahkan musuh, membaca petunjuk, dan mempersiapkan diri sebelum melawan boss pada level terakhir.
Game ini dibuat dengan gaya pixel art. Pemain dapat berganti karakter antara Reno dan Percy. Reno berperan sebagai karakter yang dapat membaca petunjuk serta berinteraksi dengan checkpoint, campfire, dan vending machine. Percy berperan sebagai partner bertarung yang dapat menyerang menggunakan tail attack dan fireball.

Anggota kelompok:
1.	Mohammad Daffa Irfan Hakim (25051204157)
2.	Mohammad Bahrul Ulum (25041204094)
3.	Akbar Hisyam Martikha (25051204251)
4.	Septian Candra Ramadhan (25051204014)
   
Fitur utama:
• Sistem karakter ganda, yaitu Reno dan Percy, dengan fungsi yang berbeda.
• Empat level utama: Grassland, Tropics, Autumn Forest, dan Winter World.
• Sistem interaksi dengan checkpoint, campfire note, dan vending machine.
• Sistem pertarungan menggunakan tail attack dan fireball.
• Musuh biasa di setiap level dan boss pada level keempat.
• Sistem health, damage, respawn, dan game over.
• Coin yang bisa dikumpulkan dari map dan drop dari musuh.
• Food dari vending machine yang dapat dibeli menggunakan coin untuk menambah darah.
• Medkit yang dapat membantu pemain memulihkan health.
• UI menu, HUD health, coin, dialog cerita, serta catatan campfire.
• Ending setelah boss berhasil dikalahkan.

Cara menjalankan project:
• Pastikan Python sudah terinstal pada laptop atau komputer.
• Install library Pygame jika belum tersedia.
• Buka folder project Reno Adventure menggunakan Visual Studio Code.
• Pastikan struktur folder assets tetap sama agar gambar, sprite, dan font dapat terbaca.
• Buka terminal pada folder project.
• Jalankan file main.py untuk memulai game.
pip install pygame
python main.py

Penjelasan implementasi OOP:
> OOP-nya ada pada pembagian class. Player ada di `player.py`, enemy di `enemy.py`, item di `item.py`, level di `level.py`, checkpoint di `checkpoint.py`, camera di `camera.py`, dan UI di `ui.py`. Beberapa class juga inheritance dari `pygame.sprite.Sprite`, sehingga bisa memakai fitur sprite dan collision dari Pygame.
> 
Screenshot tampilan program:

