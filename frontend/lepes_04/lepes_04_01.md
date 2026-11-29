## Valutaváltás 1.rész

Nézzük először a logikai részt:

```jsx
// Valutaátváltás
const [penznem, setPenznem] = useState('forint');

function atvalt(pn) {
    console.log(pn);

    if (pn === 'forint') {
        setPenznem('euro');
    } else {
        setPenznem('forint');
    }
}
```

### Lényeg:

- **useState('forint')** – létrehoz egy React állapotot, amelynek kezdeti értéke a 'forint' szöveg.
- **penznem** – az aktuális pénznem állapotértékét tárolja.
- **setPenznem** – a penznem állapot módosítására szolgáló setter függvény.
- **function atvalt(pn)** – létrehoz egy atvalt nevű függvényt, amely egy pn paramétert fogad.
- **pn** – a függvénynek átadott értéket tárolja, amely a függvényen belül felhasználható.
- **console.log(pn)** – a pn paraméter aktuális értékét megjeleníti a konzolon.
- **if (pn === 'forint')** – ellenőrzi, hogy a paraméter értéke 'forint'-e.
- **setPenznem('euro')** – ha a feltétel igaz, az állapot értékét 'euro'-ra módosítja.
- **else** – akkor fut le, ha az if feltétele hamis.
- **setPenznem('forint')** – a pénznem állapotát 'forint'-ra állítja vissza.

A kód feladata, hogy a pn paraméter értékétől függően a React penznem állapotát forintról euróra, illetve euróról forintra változtassa.

A teljes LegoFigures.jsx állomány:

```jsx
import { useEffect, useState } from 'react';
import './LegoFigures.css';

const LegoFigures = () => {
    // Lego-figurák lekérése szerverről
    const [legoFigures, setLegoFigures] = useState([]);

    useEffect(() => {
        const adatlekerAdatbazisbol = async () => {
            try {
                const response = await fetch('http://localhost:3600/api/frontend-lego-leker');

                const valasz = await response.json();

                if (response.ok) {
                    const legoFigurak = valasz.legoFigurak;
                    setLegoFigures(legoFigurak);
                } else {
                    throw new Error(valasz.msg);
                }
            } catch (error) {
                console.error(`Adatlekérés hiba: ${error.message}`);
            }
        };

        adatlekerAdatbazisbol();
    }, []);

    // Valutaátváltás
    const [penznem, setPenznem] = useState('forint');

    function atvalt(pn) {
        console.log(pn);

        if (pn === 'forint') {
            setPenznem('euro');
        } else {
            setPenznem('forint');
        }
    }

    return (
        <div className="lego-figures-kontener">
            <h1>Lego Figurák</h1>
            <div className="figures-kontener">
                {legoFigures.map((figure) => (
                    <div
                        key={figure._id}
                        className="lego-figure-kontener">
                        <h3>{figure.magyarNev}</h3>
                        <p>Ár: {figure.ar} Ft</p>
                        <div className="kep-kontener">
                            <img
                                src={`/images/${figure.kep}`}
                                alt={figure.magyarNev}
                            />
                        </div>
                        <p>{figure.magyarMegjegyzes}</p>
                    </div>
                ))}
            </div>
        </div>
    );
};

export default LegoFigures;
```
