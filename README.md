#include <iostream>
#include <vector>
#include <fstream>
#include <string>
#include <limits>
#include <algorithm>
#include <iomanip> // Untuk setw (kerapian tabel)
#include <map>     // Untuk pengelompokan bulan

using namespace std;

// ================= KELAS ADMIN (LOGIN) ==================
class Admin {
private:
    string username;
    string password;

public:
    Admin() {
        username = "admin"; 
        password = "123";   
    }

    bool login() {
        string inputUser, inputPass;
        int percobaan = 0;

        while (percobaan < 3) {
            cout << "\n==============================\n";
            cout << "      LOGIN SYSTEM RENTAL     \n";
            cout << "==============================\n";
            cout << "Username : "; cin >> inputUser;
            cout << "Password : "; cin >> inputPass;

            if (inputUser == username && inputPass == password) {
                cout << "\nLogin Berhasil! Selamat datang.\n";
                return true;
            } else {
                cout << "\nUsername atau Password salah!\n";
                percobaan++;
                cout << "Sisa percobaan: " << (3 - percobaan) << endl;
            }
        }
        cout << "\nAnda salah 3x. Program berhenti.\n";
        return false;
    }
};

// ================= KELAS MOTOR ==================
class Motor {
public:
    int id;
    string merk;
    string plat;
    int harga;
    bool tersedia;
    int id_penyewa;
    int lama_sewa; 

    Motor(int id, string merk, string plat, int harga, bool tersedia = true, int id_penyewa = 0, int lama_sewa = 0)
        : id(id), merk(merk), plat(plat), harga(harga), tersedia(tersedia), id_penyewa(id_penyewa), lama_sewa(lama_sewa) {}

    void display() {
        cout << "ID: " << id
             << " | Merk: " << merk
             << " | Plat: " << plat
             << " | Harga: Rp " << harga << "/hari";
        
        if (!tersedia) {
             cout << " | STATUS: DISEWA (ID Pen: " << id_penyewa 
                  << ", Durasi: " << lama_sewa << " hari)";
        } else {
             cout << " | STATUS: TERSEDIA";
        }
        cout << endl;
    }
};

// ================= KELAS PENYEWA ==================
class Penyewa {
public:
    int id;
    string nama;
    string kontak;

    Penyewa(int id, string nama, string kontak)
        : id(id), nama(nama), kontak(kontak) {}

    void display() {
        cout << "ID: " << id
             << " | Nama: " << nama
             << " | Kontak: " << kontak
             << endl;
    }
};

// ================= KELAS TRANSAKSI (RIWAYAT) ==================
class Transaksi {
public:
    int idTransaksi;
    int idMotor;
    int idPenyewa;
    string tanggal;
    int lamaSewa;
    long long totalBiaya;
    bool isSelesai; // false = sedang jalan, true = sudah kembali

    Transaksi(int idT, int idM, int idP, string tgl, int lama, long long biaya, bool selesai = false)
        : idTransaksi(idT), idMotor(idM), idPenyewa(idP), tanggal(tgl), lamaSewa(lama), totalBiaya(biaya), isSelesai(selesai) {}

    void display() {
        cout << "TRX-" << idTransaksi 
             << " | Motor ID: " << idMotor
             << " | Penyewa ID: " << idPenyewa
             << " | Tgl: " << tanggal
             << " | Biaya: Rp " << totalBiaya
             << " | Status: " << (isSelesai ? "SELESAI" : "AKTIF") << endl;
    }
};

// ================= KELAS RENTAL SYSTEM ==================
class RentalSystem {
private:
    vector<Motor> listMotor;
    vector<Penyewa> listPenyewa;
    vector<Transaksi> listTransaksi;

    int inputAngka(const string& pesan) {
        int nilai;
        while (true) {
            cout << pesan;
            cin >> nilai;
            if (cin.fail()) {
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                cout << "Input tidak valid! Masukkan angka.\n";
            } else {
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                break;
            }
        }
        return nilai;
    }

    int getNextIdTransaksi() {
        if (listTransaksi.empty()) return 1;
        int maxId = 0;
        for (auto &t : listTransaksi) {
            if (t.idTransaksi > maxId) maxId = t.idTransaksi;
        }
        return maxId + 1;
    }

    bool isMotorIdExist(int id) {
        for (auto &m : listMotor) { if (m.id == id) return true; }
        return false;
    }

    bool isPenyewaIdExist(int id) {
        for (auto &p : listPenyewa) { if (p.id == id) return true; }
        return false;
    }

public:
    RentalSystem() {}

    // --- UTILITY ---
    void clearScreen() {
        #ifdef _WIN32
            system("cls");
        #else
            system("clear");
        #endif
    }

    void pauseScreen() {
        cout << "\nTekan Enter untuk melanjutkan...";
        cin.ignore(numeric_limits<streamsize>::max(), '\n'); // clears buffer if any
        cin.get();
    }

    // ==========================================
    // BAGIAN 1: CRUD MOTOR
    // ==========================================
    void tambahMotor() {
        int id = inputAngka("ID Motor: ");
        if (isMotorIdExist(id)) { cout << "ID sudah ada!\n"; return; }
        
        string merk, plat;
        do { cout << "Merk: "; getline(cin, merk); } while(merk.empty());
        do { cout << "Plat: "; getline(cin, plat); } while(plat.empty());

        int harga = inputAngka("Harga/hari: ");
        
        listMotor.push_back(Motor(id, merk, plat, harga));
        cout << "Motor berhasil ditambahkan!\n";
    }

    void tampilkanMotor() {
        if (listMotor.empty()) { cout << "Data kosong.\n"; return; }
        cout << "\n=== DAFTAR SEMUA MOTOR ===\n";
        for (auto &m : listMotor) m.display();
    }

    void tampilkanMotorTersedia() {
        cout << "\n=== MOTOR TERSEDIA ===\n";
        bool found = false;
        for (auto &m : listMotor) {
            if (m.tersedia) { m.display(); found = true; }
        }
        if (!found) cout << "Tidak ada motor tersedia.\n";
    }

    void editMotor() {
        tampilkanMotor();
        if (listMotor.empty()) return;
        int id = inputAngka("\nID Motor yang diedit: ");
        for (auto &m : listMotor) {
            if (m.id == id) {
                if (!m.tersedia) { cout << "Motor sedang disewa. Hanya bisa edit data dasar.\n"; }
                string merk, plat;
                cout << "Merk Baru (Enter skip): "; getline(cin, merk);
                if (!merk.empty()) m.merk = merk;
                
                cout << "Plat Baru (Enter skip): "; getline(cin, plat);
                if (!plat.empty()) m.plat = plat;

                if (m.tersedia) {
                    string hargaStr;
                    cout << "Harga Baru (Enter skip): "; getline(cin, hargaStr);
                    if(!hargaStr.empty()) {
                        try { m.harga = stoi(hargaStr); } catch(...) {}
                    }
                }
                cout << "Data diperbarui.\n";
                return;
            }
        }
        cout << "ID tidak ditemukan.\n";
    }

    void hapusMotor() {
        tampilkanMotor();
        if (listMotor.empty()) return;
        int id = inputAngka("\nID Motor hapus: ");
        for (auto it = listMotor.begin(); it != listMotor.end(); ++it) {
            if (it->id == id) {
                if (!it->tersedia) { cout << "Gagal! Motor sedang disewa.\n"; return; }
                listMotor.erase(it);
                cout << "Motor dihapus.\n";
                return;
            }
        }
        cout << "ID tidak ditemukan.\n";
    }

    void resetDataMotor() {
        if (listMotor.empty()) { cout << "Data sudah kosong.\n"; return; }
        
        for (auto &m : listMotor) {
            if (!m.tersedia) {
                cout << "\n[GAGAL] Tidak bisa Reset! Motor ID " << m.id << " masih disewa.\n";
                return;
            }
        }

        char konfirmasi;
        cout << "\nPERINGATAN: Hapus SEMUA data motor? (y/n): "; 
        cin >> konfirmasi; cin.ignore(numeric_limits<streamsize>::max(), '\n');

        if (konfirmasi == 'y' || konfirmasi == 'Y') {
            listMotor.clear();
            saveFile(); 
            cout << "Semua data motor berhasil dihapus (Reset).\n";
        }
    }

    void kelolaMotor() {
        int pil;
        do {
            cout << "\n--- KELOLA DATA MOTOR ---\n";
            cout << "1. Tambah Motor\n";
            cout << "2. Tampilkan Semua Motor\n";
            cout << "3. Edit Motor\n";
            cout << "4. Hapus Motor (Satu)\n";
            cout << "5. RESET SEMUA DATA MOTOR\n"; 
            cout << "0. Kembali\n";
            cout << "Pilih: ";
            if (!(cin >> pil)) { cin.clear(); cin.ignore(); pil = -1; } else cin.ignore();
            
            switch(pil) {
                case 1: tambahMotor(); break;
                case 2: tampilkanMotor(); break;
                case 3: editMotor(); break;
                case 4: hapusMotor(); break;
                case 5: resetDataMotor(); break; 
            }
             if (pil != 0) pauseScreen();
        } while(pil != 0);
    }

    // ==========================================
    // BAGIAN 2: CRUD PENYEWA
    // ==========================================
    int tambahPenyewaInline() {
        cout << "\n--- INPUT DATA PENYEWA BARU ---\n";
        int id = inputAngka("ID Penyewa Baru: ");
        if (isPenyewaIdExist(id)) { cout << "ID sudah ada!\n"; return -1; }
        
        string nama, kontak;
        do { cout << "Nama: "; getline(cin, nama); } while (nama.empty());
        do { cout << "Kontak: "; getline(cin, kontak); } while (kontak.empty());

        listPenyewa.push_back(Penyewa(id, nama, kontak));
        cout << "Data Penyewa Berhasil Disimpan.\n";
        return id;
    }

    void tampilkanPenyewa() {
        if (listPenyewa.empty()) { cout << "Data kosong.\n"; return; }
        cout << "\n=== DAFTAR SEMUA PENYEWA ===\n";
        for (auto &p : listPenyewa) p.display();
    }

    void editPenyewa() {
        tampilkanPenyewa();
        if (listPenyewa.empty()) return;
        int id = inputAngka("\nID Penyewa edit: ");
        for (auto &p : listPenyewa) {
            if (p.id == id) {
                string nama, kontak;
                cout << "Nama Baru (Enter skip): "; getline(cin, nama);
                if (!nama.empty()) p.nama = nama;
                cout << "Kontak Baru (Enter skip): "; getline(cin, kontak);
                if (!kontak.empty()) p.kontak = kontak;
                cout << "Data diperbarui.\n";
                return;
            }
        }
        cout << "ID Penyewa tidak ditemukan.\n";
    }

    void hapusPenyewa() {
        tampilkanPenyewa();
        if (listPenyewa.empty()) return;
        int id = inputAngka("\nID Penyewa hapus: ");
        
        for (auto &m : listMotor) {
            if (m.id_penyewa == id) {
                cout << "GAGAL! Penyewa ini sedang menyewa motor (ID Motor: " << m.id << ").\n";
                return;
            }
        }
        
        for (auto it = listPenyewa.begin(); it != listPenyewa.end(); ++it) {
            if (it->id == id) {
                listPenyewa.erase(it);
                cout << "Data penyewa berhasil dihapus.\n";
                return;
            }
        }
        cout << "ID Penyewa tidak ditemukan.\n";
    }

    void resetDataPenyewa() {
        if (listPenyewa.empty()) { cout << "Data sudah kosong.\n"; return; }

        for (auto &m : listMotor) {
            if (!m.tersedia) {
                cout << "\n[GAGAL] Tidak bisa Reset! Masih ada motor yang sedang disewa.\n";
                return;
            }
        }

        char konfirmasi;
        cout << "\nPERINGATAN: Hapus SEMUA data penyewa? (y/n): "; 
        cin >> konfirmasi; cin.ignore(numeric_limits<streamsize>::max(), '\n');

        if (konfirmasi == 'y' || konfirmasi == 'Y') {
            listPenyewa.clear();
            saveFile(); 
            cout << "Semua data penyewa berhasil dihapus (Reset).\n";
        }
    }

    void kelolaPenyewa() {
        int pil;
        do {
            cout << "\n--- KELOLA DATA PENYEWA ---\n";
            cout << "1. Tampilkan Semua Penyewa\n"; 
            cout << "2. Edit Penyewa\n";
            cout << "3. Hapus Penyewa\n";
            cout << "4. RESET SEMUA DATA PENYEWA\n"; 
            cout << "0. Kembali\n";
            cout << "Pilih: ";
            if (!(cin >> pil)) { cin.clear(); cin.ignore(); pil = -1; } else cin.ignore();

            switch(pil) {
                case 1: tampilkanPenyewa(); break;
                case 2: editPenyewa(); break;
                case 3: hapusPenyewa(); break;
                case 4: resetDataPenyewa(); break; 
            }
            if (pil != 0) pauseScreen();
        } while(pil != 0);
    }

    // ==========================================
    // BAGIAN 3: TRANSAKSI & RIWAYAT
    // ==========================================
    void sewaMotor() {
        cout << "\n--- PILIH MOTOR ---\n";
        tampilkanMotorTersedia();
        bool adaMotor = false;
        for(auto &m : listMotor) if(m.tersedia) adaMotor = true;
        if(!adaMotor) return;

        // --- Pilih Penyewa ---
        int idPenyewa = -1;
        string namaPenyewa = "";
        cout << "\n1. Penyewa Baru\n2. Penyewa Lama\n0. Batal\n";
        int opsi = inputAngka("Pilih: ");

        if (opsi == 1) {
            idPenyewa = tambahPenyewaInline();
            if (idPenyewa == -1) return;
            for(auto &p : listPenyewa) if(p.id == idPenyewa) namaPenyewa = p.nama;
        } else if (opsi == 2) {
            tampilkanPenyewa();
            if (listPenyewa.empty()) return;
            idPenyewa = inputAngka("ID Penyewa: ");
            bool ketemu = false;
            for(auto &p : listPenyewa) {
                if(p.id == idPenyewa) { namaPenyewa = p.nama; ketemu = true; break; }
            }
            if(!ketemu) { cout << "ID tidak ditemukan.\n"; return; }
        } else return;

        // --- Proses Transaksi ---
        int idM = inputAngka("\nID Motor yang disewa: ");
        for (auto &m : listMotor) {
            if (m.id == idM) {
                if (!m.tersedia) { cout << "Motor sedang disewa!\n"; return; }
                
                int hari = inputAngka("Lama sewa (hari): ");
                if (hari <= 0) { cout << "Minimal 1 hari.\n"; return; }

                string tgl;
                cout << "Tanggal Sewa (cth: 02-12-2025): "; getline(cin, tgl);

                long long totalBiaya = (long long)m.harga * hari;

                // Update Motor
                m.tersedia = false;
                m.id_penyewa = idPenyewa;
                m.lama_sewa = hari;

                // Catat Transaksi
                int idTrx = getNextIdTransaksi();
                listTransaksi.push_back(Transaksi(idTrx, idM, idPenyewa, tgl, hari, totalBiaya, false));

                cout << "\n=== TRANSAKSI SUKSES (TRX-" << idTrx << ") ===\n";
                cout << "Motor: " << m.merk << " | Penyewa: " << namaPenyewa << endl;
                cout << "Total Biaya: Rp " << totalBiaya << endl;
                return;
            }
        }
        cout << "Motor tidak ditemukan.\n";
    }

    void kembalikanMotor() {
        int idM = inputAngka("ID Motor yang dikembalikan: ");
        
        bool foundMotor = false;
        for (auto &m : listMotor) {
            if (m.id == idM) {
                if (m.tersedia) { cout << "Motor ini statusnya memang tersedia (tidak disewa).\n"; return; }
                
                foundMotor = true;
                
                bool foundTrx = false;
                for (auto &t : listTransaksi) {
                    if (t.idMotor == idM && t.isSelesai == false) {
                        t.isSelesai = true; 
                        foundTrx = true;
                        cout << "\n[INFO] Transaksi TRX-" << t.idTransaksi << " ditutup.\n";
                        break;
                    }
                }

                m.tersedia = true;
                m.id_penyewa = 0;
                m.lama_sewa = 0;
                cout << "Motor " << m.merk << " berhasil dikembalikan. Status: TERSEDIA.\n";
                
                if (!foundTrx) cout << "(Note: Tidak ditemukan transaksi aktif, mungkin data lama).\n";
                return;
            }
        }
        if (!foundMotor) cout << "ID Motor tidak ditemukan.\n";
    }

    void resetRiwayat() {
        if (listTransaksi.empty()) { cout << "Riwayat kosong.\n"; return; }
        
        for (auto &t : listTransaksi) {
            if (!t.isSelesai) {
                cout << "GAGAL! Masih ada motor yang belum dikembalikan (Transaksi Aktif).\n";
                return;
            }
        }

        char k;
        cout << "Hapus SEMUA riwayat transaksi? (y/n): "; cin >> k; cin.ignore();
        if (k == 'y' || k == 'Y') {
            listTransaksi.clear();
            saveFile();
            cout << "Riwayat berhasil di-reset.\n";
        }
    }

    void tampilkanRiwayat() {
        if (listTransaksi.empty()) { cout << "Belum ada riwayat transaksi.\n"; return; }
        
        cout << "\n================================ RIWAYAT TRANSAKSI ================================\n";
        cout << left << setw(8) << "ID TRX" 
             << setw(10) << "ID Motor" 
             << setw(12) << "ID Penyewa" 
             << setw(15) << "Tanggal" 
             << setw(15) << "Biaya" 
             << setw(10) << "Status" << endl;
        cout << "-----------------------------------------------------------------------------------\n";
        
        long long totalMasuk = 0;
        for (auto &t : listTransaksi) {
            cout << left << setw(8) << ("T-" + to_string(t.idTransaksi))
                 << setw(10) << t.idMotor
                 << setw(12) << t.idPenyewa
                 << setw(15) << t.tanggal
                 << setw(15) << ("Rp " + to_string(t.totalBiaya))
                 << setw(10) << (t.isSelesai ? "SELESAI" : "AKTIF") << endl;
            totalMasuk += t.totalBiaya;
        }
        cout << "-----------------------------------------------------------------------------------\n";
        cout << "TOTAL PENDAPATAN (SEMUA): Rp " << totalMasuk << endl;
        
        cout << "\nKetik '1' untuk Hapus Riwayat, '0' Kembali: ";
        int opsi; cin >> opsi; cin.ignore();
        if (opsi == 1) resetRiwayat();
    }

    // ============ FITUR BARU: LAPORAN BULANAN ============
    void tampilkanLaporanBulanan() {
        if (listTransaksi.empty()) {
            cout << "Belum ada riwayat transaksi untuk dihitung.\n";
            return;
        }

        map<string, long long> laporan;

        for (const auto& t : listTransaksi) {
            string tgl = t.tanggal;
            // Format: DD-MM-YYYY. Cari tanda '-' pertama.
            size_t posisiDash = tgl.find('-');
            
            string periode;
            if (posisiDash != string::npos) {
                // Ambil string setelah dash pertama (MM-YYYY)
                periode = tgl.substr(posisiDash + 1);
            } else {
                periode = "Format Salah";
            }

            laporan[periode] += t.totalBiaya;
        }

        cout << "\n=== LAPORAN PENDAPATAN PER BULAN ===\n";
        cout << left << setw(20) << "Periode (Bulan-Thn)" 
             << setw(20) << "Total Pendapatan" << endl;
        cout << "------------------------------------\n";

        long long totalKeseluruhan = 0;
        for (const auto& item : laporan) {
            cout << left << setw(20) << item.first 
                 << "Rp " << item.second << endl;
            totalKeseluruhan += item.second;
        }
        cout << "------------------------------------\n";
        cout << left << setw(20) << "GRAND TOTAL:" << "Rp " << totalKeseluruhan << endl;
    }

    // ==========================================
    // BAGIAN 4: FILE HANDLING
    // ==========================================
    void saveFile() {
        ofstream fMotor("motor_data.txt");
        if(fMotor.is_open()){
            for(auto &m : listMotor) 
                fMotor << m.id << endl << m.merk << endl << m.plat << endl << m.harga << endl << m.tersedia << endl << m.id_penyewa << endl << m.lama_sewa << endl;
            fMotor.close();
        }

        ofstream fPenyewa("penyewa_data.txt");
        if(fPenyewa.is_open()){
            for(auto &p : listPenyewa) 
                fPenyewa << p.id << endl << p.nama << endl << p.kontak << endl;
            fPenyewa.close();
        }

        ofstream fTrx("transaksi_data.txt");
        if(fTrx.is_open()){
            for(auto &t : listTransaksi) 
                fTrx << t.idTransaksi << endl << t.idMotor << endl << t.idPenyewa << endl << t.tanggal << endl << t.lamaSewa << endl << t.totalBiaya << endl << t.isSelesai << endl;
            fTrx.close();
        }
    }

    void loadFile() {
        ifstream fMotor("motor_data.txt");
        if (fMotor.is_open()) {
            listMotor.clear();
            int id, harga, idp, ls; bool av; string mk, pl;
            while (fMotor >> id) {
                fMotor.ignore(); getline(fMotor, mk); getline(fMotor, pl);
                fMotor >> harga >> av >> idp >> ls;
                listMotor.push_back(Motor(id, mk, pl, harga, av, idp, ls));
            }
            fMotor.close();
        }

        ifstream fPenyewa("penyewa_data.txt");
        if (fPenyewa.is_open()) {
            listPenyewa.clear();
            int id; string nm, kt;
            while (fPenyewa >> id) {
                fPenyewa.ignore(); getline(fPenyewa, nm); getline(fPenyewa, kt);
                listPenyewa.push_back(Penyewa(id, nm, kt));
            }
            fPenyewa.close();
        }

        ifstream fTrx("transaksi_data.txt");
        if (fTrx.is_open()) {
            listTransaksi.clear();
            int idT, idM, idP, lm; long long tot; bool sel; string tgl;
            while (fTrx >> idT) {
                fTrx >> idM >> idP;
                fTrx.ignore(); getline(fTrx, tgl);
                fTrx >> lm >> tot >> sel;
                listTransaksi.push_back(Transaksi(idT, idM, idP, tgl, lm, tot, sel));
            }
            fTrx.close();
        }
    }
};

// ================= MAIN PROGRAM ==================
int main() {
    RentalSystem app;
    app.loadFile(); 

    Admin admin;
    if (!admin.login()) return 0; 

    int pilihan;
    do {
        app.clearScreen(); 
        cout << "\n==== RENTAL MOTOR SYSTEM ====\n";
        cout << "1. Kelola Data Motor\n"; 
        cout << "2. Kelola Data Penyewa\n"; 
        cout << "3. Sewa Motor (+ Input Transaksi)\n"; 
        cout << "4. Kembalikan Motor\n";
        cout << "5. Tampilkan Riwayat Transaksi\n"; 
        cout << "6. Laporan Pendapatan Bulanan\n"; // <--- Updated
        cout << "7. Simpan Data ke File\n";
        cout << "0. Keluar\n";
        cout << "Pilih menu: ";
        
        if (!(cin >> pilihan)) {
            cin.clear(); cin.ignore(numeric_limits<streamsize>::max(), '\n'); pilihan = -1;
        } else cin.ignore(numeric_limits<streamsize>::max(), '\n');

        switch (pilihan) {
            case 1: app.kelolaMotor(); break;
            case 2: app.kelolaPenyewa(); break;
            case 3: app.sewaMotor(); break;
            case 4: app.kembalikanMotor(); break;
            case 5: app.tampilkanRiwayat(); break;
            case 6: app.tampilkanLaporanBulanan(); break; // <--- Updated
            case 7: 
                app.saveFile(); 
                cout << "Data berhasil disimpan manual.\n";
                break;
            case 0: 
                cout << "Menyimpan data otomatis...\n";
                app.saveFile(); 
                cout << "Terima kasih.\n"; 
                break;
            default: cout << "Menu salah.\n";
        }
        if (pilihan != 0) app.pauseScreen();

    } while (pilihan != 0);

    return 0;
}

