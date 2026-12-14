# <h1 align="center">Laporan Praktikum Modul 13 MULTI LINKED LIST</h1>
<p align="center">Muhammad Haidar Az Zacky - 109082530035</p>

## Dasar Teori
# MULTI LINKED LIST

## 13.1 Multi Linked List

**Multi Linked List** adalah kumpulan beberapa list yang saling berhubungan. Setiap elemen pada satu list bisa punya list sendiri. List yang di atas disebut **list induk (parent)**, dan list milik tiap elemen induk disebut **list anak (child)**. Contohnya: satu kategori menu (induk) punya banyak menu makanan (anak), atau satu pegawai (induk) punya beberapa anak (anak) [1].

```
first                                   last
  |                                       |
  v                                       v
[Induk 1] <--> [Induk 2] <--> [Induk 3]
  |                              |
  v                              v
[Anak 1]                       [Anak 1]
  ^ |                            ^ |
  | v                            | v
[Anak 2]                       [Anak 2]
```

Jadi pada multi linked list ada dua jenis list: list induk (hanya satu) dan list anak (satu untuk setiap induk). Struktur ini cocok untuk data yang punya hubungan "satu punya banyak", misalnya kategori dan isinya.

Linked list secara umum punya beberapa jenis, yaitu singly (satu penunjuk ke depan), doubly (penunjuk ke depan dan belakang), circular (elemen terakhir menunjuk kembali ke elemen pertama), dan doubly circular [3]. Keunggulan linked list dibanding array adalah ukurannya fleksibel dan memorinya dialokasikan saat dibutuhkan [2][6]. Linked list juga dipakai pada aplikasi nyata, misalnya untuk menyimpan urutan marker pada aplikasi *augmented reality* [4].

### 13.1.1 Insert

**A. Insert Anak**

Sebelum menambah anak, **induknya harus ketemu dulu**, karena anak disimpan di dalam list milik induk. Langkah untuk insert last pada anak:
1. Buat elemen anak baru (`next` dan `prev` diisi `Nil`).
2. Cari elemen induk yang dituju.
3. Telusuri list anak milik induk itu sampai elemen terakhir.
4. Sambungkan elemen baru di belakang elemen terakhir.

**B. Insert Induk**

Sama dengan insert pada singly, doubly, dan circular linked list: bisa di awal (first), di akhir (last), atau setelah elemen tertentu (after).

### 13.1.2 Delete

**A. Delete Anak**

Sama seperti insert, induknya dicari dulu agar posisi anak yang akan dihapus diketahui. Setelah itu elemen anak dilepas dari list anak lalu memorinya dilepas.

**B. Delete Induk**

Saat sebuah induk dihapus, **semua anaknya harus ikut dihapus**. Jika tidak, elemen anak tetap tersimpan di memori tanpa ada yang menunjuk (memori bocor).

## 13.2 ADT Multilist

ADT (*Abstract Data Type*) multilist disimpan di file `*.h` (deklarasi) dan `*.cpp` (isi fungsi). Fungsi-fungsinya dibagi untuk list induk dan list anak:

| Kelompok | Fungsi untuk induk | Fungsi untuk anak |
|---|---|---|
| Cek dan buat list | `ListEmpty`, `CreateList` | `ListEmptyAnak`, `CreateListAnak` |
| Memori | `alokasi`, `dealokasi` | `alokasiAnak`, `dealokasiAnak` |
| Pencarian | `findElm`, `fFindElm`, `findBefore` | `findElm`, `fFindElmanak`, `findBeforeAnak` |
| Penambahan | `insertFirst`, `insertAfter`, `insertLast` | `insertFirstAnak`, `insertAfterAnak`, `insertLastAnak` |
| Penghapusan | `delFirst`, `delLast`, `delAfter`, `delP` | `delFirstAnak`, `delLastAnak`, `delAfterAnak`, `delPAnak` |
| Proses semua elemen | `printInfo`, `nbList`, `delAll` | `printInfoAnak`, `nbListAnak` |

## 13.3 Circular Linked List

Pada **circular linked list**, elemen terakhir tidak menunjuk `Nil`, tetapi menunjuk kembali ke elemen pertama sehingga list membentuk lingkaran.

```
First
  |
  v
[Ali] -> [Bobi] -> [Danu] -> [Eli]
  ^                            |
  +----------------------------+
```

Akibatnya, penelusuran tidak bisa berhenti saat bertemu `Nil`. Penelusuran harus berhenti ketika sudah **kembali ke elemen pertama** (`First`), sehingga biasanya memakai perulangan `do...while`. Konsep melingkar juga dipakai pada *circular queue* agar tempat yang kosong bisa dipakai lagi tanpa menggeser data [5][6].



## Guided

### 1. mll.h

```C++
#ifndef MLL_H
#define MLL_H

#include <iostream>
#include <string>

using namespace std;

struct DataMakanan
{
    string idMakanan;
    string namaMakanan;
    float harga;
};

struct KategoriMakanan
{
    string idKategori;
    string namaKategori;
};

typedef struct nodeParent *NodeParent;
typedef struct nodeChild *NodeChild;

struct nodeChild
{
    DataMakanan isidata;
    NodeChild next;
    NodeChild prev;
};

struct listAnak
{
    NodeChild first;
    NodeChild last;
};

struct nodeParent
{
    KategoriMakanan isidata;
    NodeParent next;
    NodeParent prev;
    listAnak L_Anak;
};

struct listInduk
{
    NodeParent first;
    NodeParent last;
};

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk);
bool isEmptyAnak(listAnak LAnak);
void createListInduk(listInduk &LInduk);
void createListAnak(listAnak &LAnak);

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori);
NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga);
void dealokasiNodeChild(NodeChild &nodeAnak);
void dealokasiNodeParent(NodeParent &nodeInduk);

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent);
void deleteFirstParent(listInduk &LInduk);
void deleteLastParent(listInduk &LInduk);
void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev);
void findParentByID(listInduk &LInduk, string IDCari);
void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori);

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild);
void deleteFirstChild(listAnak &LAnak);
void deleteLastChild(listAnak &LAnak);
void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev);
void findChildByID(listInduk &LInduk, string IDCari);
void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga);

// operasi print
void printStrukturMLL(listInduk &LInduk);
void printListInduk(listInduk &LInduk);
void printListAnak(listInduk &LInduk, NodeParent nodeInduk);

// operasi hapus list
void hapusListInduk(listInduk &LInduk);
void hapusListAnak(listAnak &LAnak);

#endif
```
File `mll.h` adalah *header* yang mendefinisikan bentuk data untuk **menu restoran**: kategori makanan sebagai induk dan menu makanan sebagai anak. Struct `DataMakanan` menyimpan id, nama, dan harga makanan, sedangkan `KategoriMakanan` menyimpan id dan nama kategori. Struct `nodeChild` adalah elemen anak (data, `next`, `prev`) dan `listAnak` menyimpan `first` dan `last` list anak. Struct `nodeParent` adalah elemen induk (data, `next`, `prev`) yang di dalamnya ada `L_Anak`, yaitu list anak miliknya sendiri. Terakhir, `listInduk` menyimpan `first` dan `last` list induk. Prototipe fungsi dibagi menjadi: cek dan buat list, alokasi dan dealokasi, operasi induk, operasi anak, cetak, dan hapus seluruh list.

### 2. mll.cpp

```C++
#include "mll.h"
#include <iostream>
#include <string>

using namespace std;

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk)
{
    if (LInduk.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

bool isEmptyAnak(listAnak LAnak)
{
    if (LAnak.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createListInduk(listInduk &LInduk)
{
    LInduk.first = LInduk.last = NULL;
}

void createListAnak(listAnak &LAnak)
{
    LAnak.first = LAnak.last = NULL;
}

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori)
{
    NodeParent nodeBaruParent = new nodeParent;
    nodeBaruParent->isidata.idKategori = idKategori;
    nodeBaruParent->isidata.namaKategori = namaKategori;
    nodeBaruParent->next = NULL;
    nodeBaruParent->prev = NULL;
    createListAnak(nodeBaruParent->L_Anak);
    return nodeBaruParent;
}

NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga)
{
    NodeChild nodeBaruChild = new nodeChild;
    nodeBaruChild->isidata.idMakanan = idMakanan;
    nodeBaruChild->isidata.namaMakanan = namaMakanan;
    nodeBaruChild->isidata.harga = harga;
    nodeBaruChild->next = NULL;
    nodeBaruChild->prev = NULL;
    return nodeBaruChild;
}

void dealokasiNodeChild(NodeChild &nodeAnak)
{
    if (nodeAnak != NULL)
    {
        nodeAnak->next = nodeAnak->prev = NULL;
        delete nodeAnak;
        nodeAnak = NULL;
    }
}

void dealokasiNodeParent(NodeParent &nodeInduk)
{
    if (nodeInduk != NULL)
    {
        nodeInduk->next = nodeInduk->prev = NULL;
        delete nodeInduk;
        nodeInduk = NULL;
    }
}

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->next = LInduk.first;
        LInduk.first->prev = nodeBaruParent;
        LInduk.first = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan pertama di list Induk!" << endl;
}

void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->prev = LInduk.last;
        LInduk.last->next = nodeBaruParent;
        LInduk.last = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan terakhir di list Induk!" << endl;
}

void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent)
{
    if (nodePrevParent == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevParent == LInduk.last)
        {
            insertLastParent(LInduk, nodeBaruParent);
            return;
        }
        else
        {
            nodeBaruParent->next = nodePrevParent->next;
            nodeBaruParent->prev = nodePrevParent;
            (nodePrevParent->next)->prev = nodeBaruParent;
            nodePrevParent->next = nodeBaruParent;
            cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam list induk setelah node parent " << nodePrevParent->isidata.namaKategori << endl;
        }
    }
}

void deleteFirstParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.first;
        if (LInduk.first == LInduk.last)
        { // KASUS KHUSUS 1 ELEMEN
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.first = LInduk.first->next;
            LInduk.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node pertama list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteLastParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.last;
        if (LInduk.first == LInduk.last)
        {
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.last = LInduk.last->prev;
            nodeHapus->prev = NULL;
            LInduk.last->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node terakhir list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeParent nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LInduk.last = nodePrev;
            }
            nodeHapus->next = NULL;
            if (nodeHapus->L_Anak.first != NULL)
            {
                hapusListAnak(nodeHapus->L_Anak);
            }
            dealokasiNodeParent(nodeHapus);
            cout << "Node parent setelah node " << nodePrev->isidata.namaKategori << " berhasil dihapus beserta anak-anaknya!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findParentByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        int index = 1;
        int ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                cout << "Data ID parent ditemukan pada list induk posisi ke-" << index << "!" << endl;
                cout << "ID : " << nodeBantu->isidata.idKategori << endl;
                cout << "Posisi dalam list induk : posisi ke-" << index << endl;
                cout << "Nama Kategori : " << nodeBantu->isidata.namaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
                index++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID parent tidak ditemukan didalam list induk!" << endl;
        }
    }
}

void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        bool ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                // Proses Update
                nodeBantu->isidata.namaKategori = newNamaKategori;
                cout << "Update Parent Berhasil!" << endl;
                cout << "Node parent dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                cout << "Nama Kategori baru  : " << newNamaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
            }
        }
        if (!ketemu)
        {
            cout << "Parent dengan ID " << IDCari << " tidak ditemukan" << endl;
        }
    }
}

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->next = LAnak.first;
        LAnak.first->prev = nodeBaruChild;
        LAnak.first = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan pertama di list Anak!" << endl;
}

void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->prev = LAnak.last;
        LAnak.last->next = nodeBaruChild;
        LAnak.last = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan terakhir di list Anak!" << endl;
}

void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild)
{
    if (nodePrevChild == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevChild == LAnak.last)
        {
            insertLastChild(LAnak, nodeBaruChild);
            return;
        }
        else
        {
            nodeBaruChild->next = nodePrevChild->next;
            nodeBaruChild->prev = nodePrevChild;
            (nodePrevChild->next)->prev = nodeBaruChild;
            nodePrevChild->next = nodeBaruChild;
            cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam list anak setelah node child " << nodePrevChild->isidata.namaMakanan << endl;
        }
    }
}

void deleteFirstChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.first;
        if (LAnak.first == LAnak.last)
        { // KASUS KHUSUS 1 ELEMEN
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.first = LAnak.first->next;
            LAnak.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node pertama list anak berhasil dihapus!" << endl;
    }
}

void deleteLastChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.last;
        if (LAnak.first == LAnak.last)
        {
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.last = LAnak.last->prev;
            nodeHapus->prev = NULL;
            LAnak.last->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node terakhir list anak berhasil dihapus!" << endl;
    }
}

void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeChild nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LAnak.last = nodePrev;
            }
            nodeHapus->next = NULL;
            dealokasiNodeChild(nodeHapus);
            cout << "Node child setelah node " << nodePrev->isidata.namaMakanan << " berhasil dihapus!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findChildByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        int ketemu = false;
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            int indexChild = 1;
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    cout << "Data ID child ditemukan pada list anak dari node parent " << nodeBantuParent->isidata.namaKategori << " pada posisi ke-" << indexChild << "!" << endl;
                    cout << "--- Data Child ---" << endl;
                    cout << "ID Child : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "Posisi dalam list anak : posisi ke-" << indexChild << endl;
                    cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                    cout << "---------------------------" << endl;
                    cout << "--- Data Parent ---" << endl;
                    cout << "ID Parent : " << nodeBantuParent->isidata.idKategori << endl;
                    cout << "Posisi dalam list induk : posisi ke-" << indexParent << endl;
                    cout << "Nama kategori : " << nodeBantuParent->isidata.namaKategori << endl;
                    ketemu = true;
                    break;
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            if (ketemu)
            {
                break;
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
                indexParent++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID child tidak ditemukan didalam list anak!" << endl;
        }
    }
}

void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        bool ketemu = false;
        // Loop Parent (karena child ada di dalam parent)
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            // Loop Child
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    // Proses Update
                    nodeBantuChild->isidata.namaMakanan = newNamaMakanan;
                    nodeBantuChild->isidata.harga = newHarga;
                    cout << "Update Child Berhasil!" << endl;
                    cout << "Lokasi : Ada di dalam Parent " << nodeBantuParent->isidata.namaKategori << endl;
                    cout << "Node child dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                    cout << "Nama Makanan Baru  : " << newNamaMakanan << endl;
                    cout << "Harga Baru : " << newHarga << endl;
                    ketemu = true;
                    break; // Break loop child
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                }
            }
            if (ketemu)
            {
                break; // Break loop parent jika sudah ketemu di dalam
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
            }
        }
        if (!ketemu)
        {
            cout << "Child dengan ID " << IDCari << " tidak ditemukan di parent manapun." << endl;
        }
    }
}

// operasi print
void printStrukturMLL(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << indexParent << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;

            // print list anak dari node parentnya
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            if (nodeBantuChild == NULL)
            {
                cout << "  (tidak ada child)" << endl;
            }
            else
            {
                int indexChild = 1;
                while (nodeBantuChild != NULL)
                {
                    cout << "  - Child " << indexChild << " :" << endl;
                    cout << "      ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "      Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "      Harga : " << nodeBantuChild->isidata.harga << endl;
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            indexParent++;
        }
    }
}

void printListInduk(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk Kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int index = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << index << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            index++;
        }
    }
}

void printListAnak(listInduk &LInduk, NodeParent nodeInduk)
{
    if (isEmptyInduk(LInduk) == true || nodeInduk == NULL)
    {
        cout << "List induk kosong atau node induk tidak valid!" << endl;
    }
    else
    {
        NodeChild nodeBantuChild = nodeInduk->L_Anak.first;
        if (nodeBantuChild == NULL)
        {
            cout << "node parent " << nodeInduk->isidata.namaKategori << " tidak memiliki list anak!" << endl;
        }
        else
        {
            cout << "=== List Anak Node Parent " << nodeInduk->isidata.namaKategori << " ===" << endl;
            int index = 1;
            while (nodeBantuChild != NULL)
            {
                cout << "Child " << index << " :" << endl;
                cout << "ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                cout << "---------------------------" << endl;
                nodeBantuChild = nodeBantuChild->next;
                index++;
            }
        }
    }
}

// operasi hapus list
void hapusListInduk(listInduk &LInduk)
{
    NodeParent nodeBantu = LInduk.first;
    while (nodeBantu != NULL)
    {
        NodeParent nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        // panggil prosedur hapusListAnak() untuk menghapus child-child nya
        hapusListAnak(nodeHapus->L_Anak);
        dealokasiNodeParent(nodeHapus);
    }
    LInduk.first = LInduk.last = NULL;
}

void hapusListAnak(listAnak &LAnak)
{
    NodeChild nodeBantu = LAnak.first;
    while (nodeBantu != NULL)
    {
        NodeChild nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        dealokasiNodeChild(nodeHapus);
    }
    LAnak.first = LAnak.last = NULL;
}
```
File `mll.cpp` berisi isi semua fungsi di `mll.h`. Kedua list bertipe doubly linked list (punya `next` dan `prev`).

*   **Cek dan buat list:** `isEmptyInduk` dan `isEmptyAnak` mengecek apakah `first` bernilai `NULL`. `createListInduk` dan `createListAnak` mengosongkan `first` dan `last`.
*   **Alokasi dan dealokasi:** `alokasiNodeParent` dan `alokasiNodeChild` membuat node baru, mengisi datanya, dan mengosongkan penunjuknya. Node induk juga langsung membuat list anaknya kosong. `dealokasiNodeParent` dan `dealokasiNodeChild` melepas node dari memori.
*   **Insert induk dan anak:** `insertFirst...` dan `insertLast...` menangani kasus list kosong lebih dulu, lalu menyambungkan node di depan atau di belakang. `insertAfter...` menyisipkan node di tengah, dan jika posisinya ternyata di akhir, fungsi memanggil `insertLast...`.
*   **Delete induk dan anak:** `deleteFirst...`, `deleteLast...`, dan `deleteAfter...` melepas node dari list lalu melepasnya dari memori, dengan kasus khusus untuk list yang hanya punya satu elemen. Khusus penghapusan induk, `hapusListAnak` dipanggil dulu supaya semua anaknya ikut terhapus.
*   **Pencarian:** `findParentByID` menelusuri list induk. `findChildByID` menelusuri list anak milik setiap induk, lalu menampilkan data anak beserta induknya dan posisinya.
*   **Update:** `updateDataParentByID` mengganti nama kategori, dan `updateDataChildByID` mengganti nama dan harga makanan, keduanya berdasarkan ID.
*   **Cetak:** `printStrukturMLL` menampilkan seluruh induk beserta anak-anaknya, `printListInduk` hanya menampilkan induk, dan `printListAnak` menampilkan anak dari satu induk.
*   **Hapus seluruh list:** `hapusListInduk` dan `hapusListAnak` menelusuri list dan melepas semua node satu per satu.

### 3. main_1.cpp

```C++
#include "mll.h"
#include <iostream>

using namespace std;

int main()
{
    // 1. Inisialisasi List
    listInduk L;
    createListInduk(L);
    cout << "=== MENU RESTORAN DIBUAT ===" << endl
         << endl;

    // 2. Membuat Data Parent (Kategori Makanan)
    // Kita simpan pointer-nya agar mudah memasukkan anak nanti
    NodeParent Kat1 = alokasiNodeParent("K01", "Makanan Berat");
    insertFirstParent(L, Kat1);

    NodeParent Kat2 = alokasiNodeParent("K02", "Minuman");
    insertAfterParent(L, Kat2, Kat1);

    NodeParent Kat3 = alokasiNodeParent("K03", "Dessert");
    insertLastParent(L, Kat3);

    cout << endl;

    // 3. Memasukkan Data Child (Menu Makanan) ke Kategori Tertentu

    // --> Isi Kategori Makanan Berat (K01)
    NodeChild Mkn1 = alokasiNodeChild("M01", "Nasi Goreng Spesial", 25000);
    insertFirstChild(Kat1->L_Anak, Mkn1);

    NodeChild Mkn2 = alokasiNodeChild("M02", "Ayam Bakar Madu", 30000);
    insertLastChild(Kat1->L_Anak, Mkn2);

    // --> Isi Kategori Minuman (K02)
    NodeChild Min1 = alokasiNodeChild("D01", "Es Teh Manis", 5000);
    insertLastChild(Kat2->L_Anak, Min1);

    NodeChild Min2 = alokasiNodeChild("D02", "Jus Alpukat", 15000);
    insertFirstChild(Kat2->L_Anak, Min2);

    // --> Isi Kategori Dessert (K03)
    NodeChild Des1 = alokasiNodeChild("S01", "Puding Coklat", 10000);
    insertLastChild(Kat3->L_Anak, Des1);
    cout << endl;

    cout << "=== TAMPILAN AWAL MENU ===" << endl;
    printStrukturMLL(L);
    cout << endl;

    // 4. Test Pencarian (Find)
    cout << "=== TEST PENCARIAN ===" << endl;
    findParentByID(L, "K02"); // Cari Kategori Minuman
    cout << "---------------------------" << endl;
    findChildByID(L, "M01"); // Cari Nasi Goreng
    cout << "---------------------------" << endl;
    findChildByID(L, "X99"); // Cari data ngawur (harus not found)
    cout << "---------------------------" << endl;
    cout << endl;

    // 5. Test Update Data
    cout << "=== TEST UPDATE ===" << endl;
    // Update Nama Kategori (Parent)
    // Mengubah "Dessert" menjadi "Makanan Penutup"
    updateDataParentByID(L, "K03", "Makanan Penutup");
    cout << "---------------------------" << endl;

    // Update Data Makanan (Child)
    // Mengubah "Nasi Goreng Spesial" jadi "Nasgor Gila", harga naik jadi 28000
    updateDataChildByID(L, "M01", "Nasgor Gila", 28000);
    cout << "---------------------------" << endl;

    cout << "\n=== SETELAH UPDATE ===" << endl;
    // Kita cek apakah data berubah
    printListInduk(L); // Cek nama kategori saja
    cout << endl;
    printListAnak(L, Kat1); // Cek list anak di kategori 1
    cout << endl;

    // 6. Test Penghapusan (Delete)
    cout << "=== TEST DELETE ===" << endl;

    // Hapus Child: Hapus Jus Alpukat (D02) dari Minuman
    cout << "> Menghapus Child D02..." << endl;
    deleteFirstChild(Kat2->L_Anak);

    // Hapus Parent: Hapus Kategori Dessert/Makanan Penutup (K03)
    // DeleteLastParent akan menghapus elemen terakhir (K03)
    cout << "> Menghapus Parent Terakhir (K03)..." << endl;
    deleteLastParent(L);

    cout << "\n=== TAMPILAN AKHIR MENU ===" << endl;
    printStrukturMLL(L);

    return 0;
}
```
File `main_1.cpp` adalah program uji yang menjalankan operasi multi linked list dalam enam tahap:

| Tahap | Yang dilakukan | Fungsi yang dipanggil |
|---|---|---|
| 1 | Membuat list induk kosong | `createListInduk` |
| 2 | Membuat 3 kategori: Makanan Berat, Minuman, Dessert | `insertFirstParent`, `insertAfterParent`, `insertLastParent` |
| 3 | Mengisi menu ke tiap kategori lalu menampilkan seluruh struktur | `insertFirstChild`, `insertLastChild`, `printStrukturMLL` |
| 4 | Mencari kategori K02, menu M01, dan menu X99 yang tidak ada | `findParentByID`, `findChildByID` |
| 5 | Mengganti nama kategori K03 dan data menu M01, lalu menampilkannya | `updateDataParentByID`, `updateDataChildByID`, `printListInduk`, `printListAnak` |
| 6 | Menghapus menu D02 dan kategori terakhir (K03), lalu menampilkan hasil akhir | `deleteFirstChild`, `deleteLastParent`, `printStrukturMLL` |

Karena `Jus Alpukat` dimasukkan dengan `insertFirstChild`, menu itu tampil sebelum `Es Teh Manis` pada kategori Minuman. Saat K03 dihapus, menu `Puding Coklat` di dalamnya ikut terhapus.

## Unguided

### 1. Perhatikan program multilist.h, buat multilist.cpp untuk implementasi semua fungsi pada multilist.h. Buat main.cpp untuk pemanggilan fungsi-fungsi tersebut.

```C++
// multilist.h
#ifndef MULTILIST_H_INCLUDED
#define MULTILIST_H_INCLUDED

#include <iostream>
using namespace std;

#define Nil NULL

typedef bool boolean;
typedef int infotypeanak;
typedef int infotypeinduk;
typedef struct elemen_list_induk *address;
typedef struct elemen_list_anak *address_anak;

struct elemen_list_anak {
    infotypeanak info;
    address_anak next, prev;
};

struct listanak {
    address_anak first, last;
};

struct elemen_list_induk {
    infotypeinduk info;
    listanak lanak;
    address next, prev;
};

struct listinduk {
    address first, last;
};

boolean ListEmpty(listinduk L);
boolean ListEmptyAnak(listanak L);
void CreateList(listinduk &L);
void CreateListAnak(listanak &L);

address alokasi(infotypeinduk P);
address_anak alokasiAnak(infotypeanak P);
void dealokasi(address P);
void dealokasiAnak(address_anak P);

address findElm(listinduk L, infotypeinduk X);
address_anak findElm(listanak Lanak, infotypeanak X);
boolean fFindElm(listinduk L, address P);
boolean fFindElmanak(listanak Lanak, address_anak P);
address findBefore(listinduk L, address P);
address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P);

void insertFirst(listinduk &L, address P);
void insertAfter(listinduk &L, address P, address Prec);
void insertLast(listinduk &L, address P);
void insertFirstAnak(listanak &L, address_anak P);
void insertAfterAnak(listanak &L, address_anak P, address_anak Prec);
void insertLastAnak(listanak &L, address_anak P);

void delFirst(listinduk &L, address &P);
void delLast(listinduk &L, address &P);
void delAfter(listinduk &L, address &P, address Prec);
void delP(listinduk &L, infotypeinduk X);
void delFirstAnak(listanak &L, address_anak &P);
void delLastAnak(listanak &L, address_anak &P);
void delAfterAnak(listanak &L, address_anak &P, address_anak Prec);
void delPAnak(listanak &L, infotypeanak X);

void printInfo(listinduk L);
int nbList(listinduk L);
void printInfoAnak(listanak Lanak);
int nbListAnak(listanak Lanak);
void delAll(listinduk &L);

#endif
```
```C++
// multilist.cpp
#include "multilist.h"

template <class L, class T>
void addFirst(L &l, T p) {
    p->prev = Nil;
    p->next = l.first;
    if (l.first) l.first->prev = p;
    else l.last = p;
    l.first = p;
}

template <class L, class T>
void addLast(L &l, T p) {
    p->next = Nil;
    p->prev = l.last;
    if (l.last) l.last->next = p;
    else l.first = p;
    l.last = p;
}

template <class L, class T>
void addAfter(L &l, T p, T prec) {
    if (prec == l.last) return addLast(l, p);
    p->prev = prec;
    p->next = prec->next;
    prec->next->prev = p;
    prec->next = p;
}

template <class L, class T>
void cabut(L &l, T p) {
    if (p->prev) p->prev->next = p->next;
    else l.first = p->next;
    if (p->next) p->next->prev = p->prev;
    else l.last = p->prev;
    p->next = p->prev = Nil;
}

boolean ListEmpty(listinduk L) { return L.first == Nil; }
boolean ListEmptyAnak(listanak L) { return L.first == Nil; }
void CreateList(listinduk &L) { L.first = L.last = Nil; }
void CreateListAnak(listanak &L) { L.first = L.last = Nil; }

address alokasi(infotypeinduk P) {
    return new elemen_list_induk{P, {Nil, Nil}, Nil, Nil};
}

address_anak alokasiAnak(infotypeanak P) {
    return new elemen_list_anak{P, Nil, Nil};
}

void dealokasi(address P) {
    address_anak A;
    while (!ListEmptyAnak(P->lanak)) {
        delFirstAnak(P->lanak, A);
        dealokasiAnak(A);
    }
    delete P;
}

void dealokasiAnak(address_anak P) { delete P; }

address findElm(listinduk L, infotypeinduk X) {
    address P = L.first;
    while (P != Nil && P->info != X) P = P->next;
    return P;
}

address_anak findElm(listanak Lanak, infotypeanak X) {
    address_anak P = Lanak.first;
    while (P != Nil && P->info != X) P = P->next;
    return P;
}

boolean fFindElm(listinduk L, address P) {
    address Q = L.first;
    while (Q != Nil && Q != P) Q = Q->next;
    return Q != Nil;
}

boolean fFindElmanak(listanak Lanak, address_anak P) {
    address_anak Q = Lanak.first;
    while (Q != Nil && Q != P) Q = Q->next;
    return Q != Nil;
}

address findBefore(listinduk L, address P) {
    return fFindElm(L, P) ? P->prev : Nil;
}

address_anak findBeforeAnak(listanak Lanak, infotypeinduk X, address_anak P) {
    if (P == Nil) P = findElm(Lanak, X);
    return fFindElmanak(Lanak, P) ? P->prev : Nil;
}

void insertFirst(listinduk &L, address P) { addFirst(L, P); }
void insertLast(listinduk &L, address P) { addLast(L, P); }
void insertAfter(listinduk &L, address P, address Prec) { addAfter(L, P, Prec); }
void insertFirstAnak(listanak &L, address_anak P) { addFirst(L, P); }
void insertLastAnak(listanak &L, address_anak P) { addLast(L, P); }
void insertAfterAnak(listanak &L, address_anak P, address_anak Prec) { addAfter(L, P, Prec); }

void delFirst(listinduk &L, address &P) {
    P = L.first;
    if (P) cabut(L, P);
}

void delLast(listinduk &L, address &P) {
    P = L.last;
    if (P) cabut(L, P);
}

void delAfter(listinduk &L, address &P, address Prec) {
    P = Prec ? Prec->next : Nil;
    if (P) cabut(L, P);
}

void delP(listinduk &L, infotypeinduk X) {
    address P = findElm(L, X);
    if (P) {
        cabut(L, P);
        dealokasi(P);
    }
}

void delFirstAnak(listanak &L, address_anak &P) {
    P = L.first;
    if (P) cabut(L, P);
}

void delLastAnak(listanak &L, address_anak &P) {
    P = L.last;
    if (P) cabut(L, P);
}

void delAfterAnak(listanak &L, address_anak &P, address_anak Prec) {
    P = Prec ? Prec->next : Nil;
    if (P) cabut(L, P);
}

void delPAnak(listanak &L, infotypeanak X) {
    address_anak P = findElm(L, X);
    if (P) {
        cabut(L, P);
        dealokasiAnak(P);
    }
}

void printInfo(listinduk L) {
    if (ListEmpty(L)) cout << "(list induk kosong)" << endl;
    for (address P = L.first; P != Nil; P = P->next) {
        cout << "Induk " << P->info << " : ";
        printInfoAnak(P->lanak);
    }
}

int nbList(listinduk L) {
    int n = 0;
    for (address P = L.first; P != Nil; P = P->next) n++;
    return n;
}

void printInfoAnak(listanak Lanak) {
    if (ListEmptyAnak(Lanak)) cout << "(tidak ada anak)";
    for (address_anak P = Lanak.first; P != Nil; P = P->next) cout << P->info << " ";
    cout << endl;
}

int nbListAnak(listanak Lanak) {
    int n = 0;
    for (address_anak P = Lanak.first; P != Nil; P = P->next) n++;
    return n;
}

void delAll(listinduk &L) {
    address P;
    while (!ListEmpty(L)) {
        delFirst(L, P);
        dealokasi(P);
    }
}
```
```C++
// main.cpp
#include "multilist.h"

int main() {
    listinduk L;
    listanak LA;
    address P;
    address_anak A;

    CreateList(L);
    CreateListAnak(LA);
    cout << "List induk kosong : " << ListEmpty(L) << endl;
    cout << "List anak kosong  : " << ListEmptyAnak(LA) << endl << endl;

    insertFirst(L, alokasi(2));
    insertFirst(L, alokasi(1));
    insertLast(L, alokasi(4));
    insertAfter(L, alokasi(3), findElm(L, 2));

    for (int i = 1; i <= 4; i++) {
        P = findElm(L, i);
        insertLastAnak(P->lanak, alokasiAnak(i * 10 + 1));
        insertFirstAnak(P->lanak, alokasiAnak(i * 10));
        insertAfterAnak(P->lanak, alokasiAnak(i * 10 + 5), findElm(P->lanak, i * 10));
    }

    cout << "=== Isi multilist ===" << endl;
    printInfo(L);
    cout << "Jumlah induk        : " << nbList(L) << endl;
    cout << "Jumlah anak induk 2 : " << nbListAnak(findElm(L, 2)->lanak) << endl << endl;

    cout << "=== Pencarian ===" << endl;
    P = findElm(L, 3);
    cout << "Sebelum induk 3    : " << findBefore(L, P)->info << endl;
    cout << "Induk 3 ada        : " << fFindElm(L, P) << endl;
    LA = findElm(L, 2)->lanak;
    cout << "Anak 25 ada        : " << (findElm(LA, 25) != Nil) << endl;
    cout << "Anak 99 ada        : " << (findElm(LA, 99) != Nil) << endl;
    cout << "Sebelum anak 25    : " << findBeforeAnak(LA, 25, Nil)->info << endl;
    cout << "Anak 21 di induk 2 : " << fFindElmanak(LA, findElm(LA, 21)) << endl << endl;

    cout << "=== Hapus anak induk 3 ===" << endl;
    P = findElm(L, 3);
    delFirstAnak(P->lanak, A);
    dealokasiAnak(A);
    delAfterAnak(P->lanak, A, P->lanak.first);
    dealokasiAnak(A);
    printInfo(L);
    delPAnak(P->lanak, 35);
    cout << "Setelah delPAnak(35) : ";
    printInfoAnak(P->lanak);
    cout << endl;

    cout << "=== Hapus induk ===" << endl;
    delFirst(L, P);
    dealokasi(P);
    delLast(L, P);
    dealokasi(P);
    printInfo(L);
    insertFirst(L, alokasi(7));
    delAfter(L, P, findElm(L, 7));
    dealokasi(P);
    delP(L, 3);
    printInfo(L);
    cout << endl;

    cout << "=== Hapus semua ===" << endl;
    delAll(L);
    printInfo(L);
    return 0;
}
```
### Output Unguided 1 :

##### Output 1
![Output-13-1.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul13_Haidar_Zacky/blob/e41b5a16506c1b02883a2f22c621ca7f676a60c4/Output%2013-1.png)

**Penjelasan Singkat:**
Soal 1 meminta isi file `multilist.cpp` untuk semua fungsi pada `multilist.h`, lalu `main.cpp` untuk mencoba semuanya. Pada program ini ada 4 induk (1 sampai 4), dan setiap induk punya 3 anak, misalnya induk 2 punya anak `20 25 21`.

**Alur Kode:**
*   **`multilist.h`**: Sama seperti `multilist.h` pada modul, dengan penyesuaian agar bisa dikompilasi: `boolean` didefinisikan sebagai `bool`, tipe `list` diganti `listinduk`, dan info induk memakai `infotypeinduk`.
*   **`multilist.cpp`**:
    *   Empat fungsi bantu (`addFirst`, `addLast`, `addAfter`, `cabut`) dibuat satu kali untuk dipakai induk dan anak, karena keduanya sama-sama doubly linked list. Fungsi `insert...` dan `del...` tinggal memanggil fungsi bantu itu.
    *   `dealokasi` untuk induk juga melepas semua anaknya, sehingga tidak ada memori yang bocor.
    *   `findElm`, `fFindElm`, `findBefore`, dan variasinya untuk anak menelusuri list sampai ketemu atau habis.
    *   `printInfo` menampilkan setiap induk beserta anak-anaknya, `nbList` dan `nbListAnak` menghitung jumlah elemen, dan `delAll` menghapus semua induk.
*   **`main.cpp`**: Membuat list, mengisi induk dan anak, lalu mencoba pencarian, penghapusan anak, penghapusan induk, dan `delAll`.

**Poin Penting:** Anak induk 2 terbentuk dalam urutan `20 25 21` karena `21` dimasukkan dengan `insertLastAnak`, `20` dengan `insertFirstAnak`, dan `25` disisipkan sesudah `20` dengan `insertAfterAnak`. Saat induk dihapus, anak-anaknya ikut terhapus.


### 2. Buatlah ADT Multi Linked list sebagai berikut di dalam file “circularlist.h”:
Buatlah implementasi ADT circular list pada file “circularlist.cpp”, lalu coba pada file “main.cpp” beserta fungsi `createData` yang disediakan. Data yang disimpan adalah data mahasiswa (nama, NIM, jenis kelamin, IPK), dan terdapat 11 fungsi: `CreateList`, `alokasi`, `dealokasi`, `insertFirst`, `insertAfter`, `insertLast`, `deleteFirst`, `deleteAfter`, `deleteLast`, `findElm` (berdasarkan NIM), dan `printInfo`.

```C++
// circularlist.h
#ifndef CIRCULARLIST_H
#define CIRCULARLIST_H

#include <iostream>
#include <string>
using namespace std;

#define Nil NULL

struct infotype {
    string nama, nim;
    char jenis_kelamin;
    float ipk;
};

typedef struct ElmList *address;

struct ElmList {
    infotype info;
    address next;
};

struct List {
    address First;
};

void CreateList(List &L);
address alokasi(infotype x);
void dealokasi(address &P);
void insertFirst(List &L, address P);
void insertAfter(List &L, address Prec, address P);
void insertLast(List &L, address P);
void deleteFirst(List &L, address &P);
void deleteAfter(List &L, address Prec, address &P);
void deleteLast(List &L, address &P);
address findElm(List L, infotype x);
void printInfo(List L);

#endif
```
```C++
// circularlist.cpp
#include "circularlist.h"

static address terakhir(List L) {
    address P = L.First;
    while (P->next != L.First) P = P->next;
    return P;
}

void CreateList(List &L) { L.First = Nil; }

address alokasi(infotype x) { return new ElmList{x, Nil}; }

void dealokasi(address &P) {
    delete P;
    P = Nil;
}

void insertFirst(List &L, address P) {
    if (L.First == Nil) P->next = P;
    else {
        P->next = L.First;
        terakhir(L)->next = P;
    }
    L.First = P;
}

void insertAfter(List &, address Prec, address P) {
    P->next = Prec->next;
    Prec->next = P;
}

void insertLast(List &L, address P) {
    if (L.First == Nil) insertFirst(L, P);
    else insertAfter(L, terakhir(L), P);
}

void deleteFirst(List &L, address &P) {
    P = L.First;
    if (P == Nil) return;
    if (P->next == P) L.First = Nil;
    else {
        terakhir(L)->next = P->next;
        L.First = P->next;
    }
    P->next = Nil;
}

void deleteAfter(List &L, address Prec, address &P) {
    P = Prec->next;
    if (P == L.First) return deleteFirst(L, P);
    Prec->next = P->next;
    P->next = Nil;
}

void deleteLast(List &L, address &P) {
    if (L.First == Nil) {
        P = Nil;
        return;
    }
    address Q = L.First;
    while (Q->next->next != L.First) Q = Q->next;
    deleteAfter(L, Q, P);
}

address findElm(List L, infotype x) {
    address P = L.First;
    if (P == Nil) return Nil;
    do {
        if (P->info.nim == x.nim) return P;
        P = P->next;
    } while (P != L.First);
    return Nil;
}

void printInfo(List L) {
    address P = L.First;
    if (P == Nil) cout << "List kosong" << endl;
    else do {
        cout << "Nama : " << P->info.nama << endl
             << "NIM : " << P->info.nim << endl
             << "L/P : " << P->info.jenis_kelamin << endl
             << "IPK : " << P->info.ipk << endl << endl;
        P = P->next;
    } while (P != L.First);
}
```
```C++
// main.cpp
#include "circularlist.h"

address createData(string nama, string nim, char jenis_kelamin, float ipk) {
    infotype x;
    x.nama = nama;
    x.nim = nim;
    x.jenis_kelamin = jenis_kelamin;
    x.ipk = ipk;
    return alokasi(x);
}

int main() {
    List L;
    address P1, P2;
    infotype x;
    CreateList(L);

    cout << "coba insert first, last, dan after" << endl;
    P1 = createData("Danu", "04", 'l', 4.0);
    insertFirst(L, P1);

    P1 = createData("Fahmi", "06", 'l', 3.45);
    insertLast(L, P1);

    P1 = createData("Bobi", "02", 'l', 3.71);
    insertFirst(L, P1);

    P1 = createData("Ali", "01", 'l', 3.3);
    insertFirst(L, P1);

    P1 = createData("Gita", "07", 'p', 3.75);
    insertLast(L, P1);

    x.nim = "07";
    P1 = findElm(L, x);
    P2 = createData("Cindi", "03", 'p', 3.5);
    insertAfter(L, P1, P2);

    x.nim = "02";
    P1 = findElm(L, x);
    P2 = createData("Hilmi", "08", 'p', 3.3);
    insertAfter(L, P1, P2);

    x.nim = "04";
    P1 = findElm(L, x);
    P2 = createData("Eli", "05", 'p', 3.4);
    insertAfter(L, P1, P2);
    printInfo(L);

    cout << "coba delete first, after, dan last" << endl;
    deleteFirst(L, P1);
    dealokasi(P1);
    x.nim = "02";
    deleteAfter(L, findElm(L, x), P1);
    dealokasi(P1);
    deleteLast(L, P1);
    dealokasi(P1);
    printInfo(L);
    return 0;
}
```
### Output Unguided 2 :

##### Output 1
![Output-13-2.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul13_Haidar_Zacky/blob/e41b5a16506c1b02883a2f22c621ca7f676a60c4/Output%2013-2.png)

![Output-13-2.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul13_Haidar_Zacky/blob/e41b5a16506c1b02883a2f22c621ca7f676a60c4/Output%2013-3.png)

![Output-13-2.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul13_Haidar_Zacky/blob/e41b5a16506c1b02883a2f22c621ca7f676a60c4/Output%2013-4.png)

**Penjelasan Singkat:**
Soal 2 meminta ADT circular linked list untuk data mahasiswa. List ini hanya punya penunjuk `next` dan satu penunjuk awal `First`. Elemen terakhir selalu menunjuk kembali ke `First`.

**Alur Kode:**
*   **`circularlist.h`**: Mendefinisikan `infotype` (nama, NIM, jenis kelamin, IPK), `ElmList` (info dan `next`), `List` (hanya `First`), dan prototipe 11 fungsi.
*   **`circularlist.cpp`**:
    *   `terakhir` (fungsi bantu): berjalan dari `First` sampai elemen yang `next`-nya `First`.
    *   `insertFirst`: jika list kosong, elemen baru menunjuk dirinya sendiri. Jika tidak, elemen baru dipasang sebelum `First` dan elemen terakhir diarahkan ke elemen baru.
    *   `insertAfter` menyisipkan elemen setelah `Prec`, dan `insertLast` memakai `insertAfter` pada elemen terakhir.
    *   `deleteFirst`, `deleteAfter`, dan `deleteLast` melepas elemen dan menjaga agar elemen terakhir tetap menunjuk ke `First`. List yang hanya punya satu elemen menjadi kosong.
    *   `findElm` mencari berdasarkan NIM dengan `do...while`, berhenti saat kembali ke `First`. Hasilnya `Nil` jika tidak ada.
    *   `printInfo` menampilkan semua mahasiswa dengan `do...while`.
*   **`main.cpp`**: Berisi fungsi `createData` dan skenario dari soal (insert first, last, dan after), ditambah percobaan `deleteFirst`, `deleteAfter`, dan `deleteLast`.

**Poin Penting:** Hasil insert mengikuti kode di soal: Cindi (03) disisipkan setelah Gita (07), Hilmi (08) setelah Bobi (02), dan Eli (05) setelah Danu (04). Pada percobaan hapus, Ali (elemen pertama), Hilmi (setelah Bobi), dan Cindi (elemen terakhir) dihapus, sehingga tersisa Bobi, Danu, Eli, Fahmi, dan Gita.

## Kesimpulan

Berdasarkan praktikum Modul 13 tentang Multi Linked List, diperoleh kesimpulan berikut:

1. **Konsep Multi Linked List:**
    *   Multi linked list adalah kumpulan list yang saling berhubungan, dengan satu **list induk** dan satu **list anak** untuk setiap elemen induk.
    *   Cocok untuk data yang berbentuk "satu punya banyak", misalnya kategori dan menu makanan [1].

2. **Operasi pada Multi Linked List:**

    | Operasi | Hal yang perlu diperhatikan |
    |---|---|
    | Insert anak | Induk harus dicari dulu, lalu anak disisipkan di list milik induk itu |
    | Insert induk | Sama seperti singly, doubly, dan circular linked list |
    | Delete anak | Induk dicari dulu, lalu anak dilepas dari list dan memorinya dilepas |
    | Delete induk | Semua anak harus ikut dihapus agar memori tidak bocor |

3. **Guided (Menu Restoran):** Kategori makanan menjadi induk dan menu menjadi anak. Program mencakup insert, pencarian, update, dan delete untuk kedua level, serta tampilan seluruh struktur.

4. **Unguided 1 (Multilist):**
    *   Semua fungsi pada `multilist.h` berhasil dibuat.
    *   Fungsi bantu yang sama dipakai untuk induk dan anak sehingga kode lebih singkat.
    *   Menghapus induk otomatis menghapus anaknya.

5. **Unguided 2 (Circular List):**

    | Jenis List | Elemen terakhir menunjuk | Cara berhenti menelusuri |
    |---|---|---|
    | Singly / doubly | `Nil` | Saat bertemu `Nil` |
    | Circular | Elemen pertama (`First`) | Saat kembali ke `First` (`do...while`) |

6. **Hal Teknis yang Perlu Diperhatikan:**
    *   Selalu tangani kasus list kosong dan list yang hanya punya satu elemen.
    *   Pada circular list, jangan memakai `Nil` sebagai tanda akhir penelusuran.
    *   Setelah elemen dilepas dari list, jangan lupa melepasnya dari memori dengan `dealokasi`.

7. **Kelebihan dan Batasan:**
    *   Linked list unggul pada ukuran yang fleksibel dan alokasi memori sesuai kebutuhan, sedangkan array lebih cepat untuk mengakses data pada posisi tertentu [2][6].
    *   Pada linked list, pencarian harus menelusuri elemen satu per satu dari awal.

## Referensi

[1] Modul Praktikum Struktur Data. (n.d.). *Modul 13: Multi Linked List*. Fakultas Informatika, Telkom University (Informatics Lab).

[2] Setiyawan, R. D., Hermawan, D., Abdillah, A. F., Mujayanah, A., & Vindua, R. (2024). Penggunaan struktur data stack dalam pemrograman C++ dengan pendekatan array dan linked list. *JUTECH: Journal Education and Technology, 5*(2), 484–498. https://doi.org/10.31932/jutech.v5i2.4263

[3] Sihombing, J. (2019). Penerapan stack dan queue pada array dan linked list dalam Java. *Jurnal Ilmiah INFOKOM, 7*(2). Politeknik Piksi Ganesha. https://garuda.kemdiktisaintek.go.id/documents/detail/3056169

[4] Wijaya, H., Wardhono, W. S., & Arwani, I. (2018). Implementasi linked list pada interaksi antar marker augmented reality untuk operand dan operator aritmetika. *Jurnal Pengembangan Teknologi Informasi dan Ilmu Komputer, 2*(9). Universitas Brawijaya. https://garuda.kemdiktisaintek.go.id/documents/detail/878550

[5] Nur Aini, S., & Kurniawan R, R. (2025). Sistem antrian pasien berbasis web dengan algoritma circular queue pada Klinik Pratama Rawat Inap Ar-Razi. *CESS (Journal of Computer Engineering, System and Science), 10*(2), 666–678. https://doi.org/10.24114/cess.v10i2.67447

[6] Fernandes, R. J. (2022). Queue fundamentals, implementation and its applications in round robin scheduling. *International Journal of Advanced Science and Engineering, 9*(1), 2556–2566. https://doi.org/10.29294/IJASE.9.1.2022.2556-2566
