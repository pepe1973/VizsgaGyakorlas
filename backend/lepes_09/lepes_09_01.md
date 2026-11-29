## Lego figurák szűrése árra

Dolgozzuk ki a GET HTTP metódust arra az esetre, ha le kell szűrni a Lego figurákat egy bizonyos árnál drágábbra.

```js
// Frontend - GET - Lego figurák szűrése árra
app.get('/api/frontend-lego-szures/:ar', async (req, res) => {
    try {
        const { ar } = req.params;
        const legoFigurak = await LegoFigureModel.find({ ar: { $gte: ar } });

        return res.status(200).json({ legoFigurak });
    } catch (error) {
        return res.status(500).json({ msg: `Adatlekérési hiba: ${error.message}` });
    }
});
```

### Lényeg:

- **app.get('/api/frontend-lego-szures/:ar', ...)** – GET végpont létrehozása, amely az URL-ben megadott ár alapján teszi lehetővé a LEGO figurák szűrését.
- **/api/frontend-lego-szures/:ar** – Az API útvonala. A :ar egy dinamikus útvonal-paraméter, amelyben a frontend által átadott árérték szerepel.
- **async (req, res) => { ... }** – Aszinkron callback függvény, amely a beérkező HTTP-kérést kezeli.
- **try { ... } catch (error) { ... }** – Hibakezelési szerkezet, amely a lekérdezés során fellépő hibák kezelésére szolgál.
- **const { ar } = req.params;** – Az objektumdestrukturálás segítségével kinyeri a kérés útvonal-paraméterei közül az ar értékét.
- **LegoFigureModel.find({ ar: { $gte: ar } })** – MongoDB-lekérdezés, amely azokat a LEGO figurákat keresi meg, amelyek ar mezőjének értéke nagyobb vagy egyenlő a megadott árnál.
- **$gte** – MongoDB összehasonlító operátor, jelentése: Greater Than or Equal (nagyobb vagy egyenlő). A megadott értékkel való összehasonlításra szolgál.
- **await LegoFigureModel.find(...)** – Megvárja az adatbázis-lekérdezés eredményét, amelyet a legoFigurak változóban tárol.
- **return res.status(200).json({ legoFigurak });** – Sikeres lekérdezés esetén 200-as HTTP-státuszkóddal JSON-formátumban visszaküldi a frontendnek a megtalált LEGO figurákat.
- **res.status(200)** – A HTTP-válasz státuszkódját 200-ra (OK) állítja.
- **res.json({ legoFigurak })** – JSON-formátumú választ küld a frontendnek, amely egy legoFigurak nevű tulajdonságban tartalmazza a lekérdezés eredményét.
- **catch (error)** – Elkapja a try blokkban keletkező hibákat.
- **return res.status(500).json({ msg: ... })** – Hiba esetén 500-as HTTP-státuszkóddal JSON-választ küld vissza, amely a hibaüzenetet tartalmazza.
- **error.message** – A keletkezett hiba szöveges üzenetét adja meg.

A végpont az URL-ben megadott ár alapján szűri a MongoDB adatbázis LEGO figuráit. A $gte operátor segítségével azokat a figurákat keresi meg, amelyek ára a megadott értékkel egyenlő vagy annál nagyobb. Sikeres lekérdezés esetén az eredményeket JSON-formátumban visszaküldi a frontendnek, hiba esetén pedig 500-as státuszkódot és hibaüzenetet ad vissza.

Folytassuk a **frontend** szerkesztését.

A teljes **server.js** állomány:

```js
// Frontend - GET - Lego figurák szűrése árra
const dotenv = require('dotenv');
dotenv.config();

const express = require('express');
const app = express();
const PORT = process.env.PORT || 3600;

const dbConnect = require('./utils/dbConnection.js');

dbConnect()
    .then(() => {
        console.log('Sikeres adatbáziscsatlakozás!');
        app.listen(PORT, () => {
            console.log(`http://localhost:${PORT}/api`);
        });
    })
    .catch((error) => {
        console.error(`Kezdési hiba: ${error.message}`);
    });

// POST - új Lego figura létrehozása
app.use(express.json());

const LegoFigureModel = require('./models/LegoFigureModel.js');

app.post('/api/new-figure', async (req, res) => {
    try {
        const { magyarNev, angolNev, ar, magyarMegjegyzes, angolMegjegyzes, penznem, kep } = req.body;
        const newLegoFigure = new LegoFigureModel({
            magyarNev,
            angolNev,
            ar,
            magyarMegjegyzes,
            angolMegjegyzes,
            penznem,
            kep,
        });

        await newLegoFigure.save();
        return res.status(201).json({ msg: 'Sikeres feltöltés!' });
    } catch (error) {
        return res.status(500).json({ msg: `Feltöltési hiba: ${error.message}` });
    }
});

// PUT - Lego figura módosítása
app.put('/api/figure-update/:id', async (req, res) => {
    try {
        const { id } = req.params;

        const { magyarNev, angolNev, ar, magyarMegjegyzes, angolMegjegyzes, penznem, kep } = req.body;

        await LegoFigureModel.findByIdAndUpdate(
            { _id: id },
            {
                $set: {
                    magyarNev,
                    angolNev,
                    ar,
                    magyarMegjegyzes,
                    angolMegjegyzes,
                    penznem,
                    kep,
                },
            },
        );

        return res.status(200).json({ msg: 'Sikeres módosítás!' });
    } catch (error) {
        return res.status(500).json({ msg: `Módosítási hiba: ${error.message}` });
    }
});

// DELETE - Lego figura törlése
app.delete('/api/figure-delete/:id', async (req, res) => {
    try {
        const { id } = req.params;

        await LegoFigureModel.findByIdAndDelete({ _id: id });

        return res.status(200).json({ msg: 'Sikeres törlés!' });
    } catch (error) {
        return res.status(500).json({ msg: `Törlési hiba: ${error.message}` });
    }
});

// Frontend - GET - az összes Lego figura lekérése
const cors = require('cors');
app.use(cors());

app.get('/api/frontend-lego-leker', async (req, res) => {
    try {
        const legoFigurak = await LegoFigureModel.find({});

        return res.status(200).json({ legoFigurak });
    } catch (error) {
        return res.status(500).json({ msg: `Adatlekérési hiba: ${error.message}` });
    }
});

// Frontend - GET - Lego figurák szűrése árra
app.get('/api/frontend-lego-szures/:ar', async (req, res) => {
    try {
        const { ar } = req.params;
        const legoFigurak = await LegoFigureModel.find({ ar: { $gte: ar } });

        return res.status(200).json({ legoFigurak });
    } catch (error) {
        return res.status(500).json({ msg: `Adatlekérési hiba: ${error.message}` });
    }
});
```
