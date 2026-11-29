## Valutaváltás 2.rész

Következik a "HTML"-es rész:

```jsx
<div className="lego-figures-kontener">
    <h1>Lego Figurák</h1>
    {penznem === 'forint' ? (
        <button onClick={() => atvalt('forint')}>Ár euróban</button>
    ) : (
        <button onClick={() => atvalt('euro')}>Ár forintban</button>
    )}

    <div className="figures-kontener">
        {legoFigures.map((figure) => (
            <div
                key={figure._id}
                className="lego-figure-kontener">
                <h3>{figure.magyarNev}</h3>
                {penznem === 'forint' ? <p>Ár: {figure.ar} Ft</p> : <p>Ár: {(figure.ar / 377).toFixed(2)} &euro;</p>}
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
```

### Lényeg:

- **lego-figures-kontener** – a teljes LEGO figura lista külső konténere.
- **&lt;h1&gt;Lego Figurák&lt;/h1&gt;** – a lista főcímét jeleníti meg.
- **penznem === 'forint'** – ellenőrzi, hogy az aktuális pénznem forint-e.
- **? (...) : (...)** – a feltételes operátor segítségével a feltétel eredményétől függően két különböző JSX-rész közül választ.
- **onClick** – a gomb kattintásakor végrehajtandó eseménykezelőt határozza meg.
- **atvalt('forint')** – forint megjelenítése esetén a gomb kattintásakor meghívja az atvalt függvényt a 'forint' paraméterrel, amely euróra váltja az állapotot.
- **atvalt('euro')** – euró megjelenítése esetén a gomb kattintásakor meghívja az atvalt függvényt az 'euro' paraméterrel, amely forintra váltja az állapotot.
- **figures-kontener** – a LEGO figurák megjelenítésére szolgáló belső konténer.
- **legoFigures.map()** – végigiterál a legoFigures tömb elemein, és minden figura számára létrehoz egy JSX-elemet.
- **figure** – a tömb aktuális LEGO figura objektumát jelöli.
- **key={figure.\_id}** – egyedi kulcsot biztosít a React számára a listaelemek követéséhez.
- **figure.magyarNev** – a LEGO figura magyar nevét jeleníti meg.
- **penznem === 'forint' ? ... : ...** – az aktuális pénznem alapján választja ki, hogy a figura árát forintban vagy euróban jelenítse meg.
- **figure.ar** – a LEGO figura forintban megadott árát tartalmazza.
- **(figure.ar / 377).toFixed(2)** – a forintban megadott árat 377-es árfolyammal elosztja, majd az eredményt két tizedesjegyre kerekített szöveges formában adja vissza.
- **&euro;** – HTML-entitás, amely az euró (€) szimbólumot jeleníti meg.
- **kep-kontener** – a LEGO figura képét tartalmazó konténer.
- **figure.kep** – a figura képének fájlnevét tartalmazza.
- **img** – a LEGO figura képét jeleníti meg.
- **alt={figure.magyarNev}** – a kép alternatív szövegét állítja be.
- **figure.magyarMegjegyzes** – a LEGO figurához tartozó magyar nyelvű megjegyzést jeleníti meg.

A JSX-kód feladata, hogy a LEGO figurák adatait megjelenítse, és egy kattintható gomb segítségével lehetővé tegye az árak forint és euró közötti átváltását. A pénznemváltás a React állapotának módosításával történik, amely az árak és a gomb feliratának újrarenderelését eredményezi.

A teljes **LegoFigures.jsx** állomány:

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
            {penznem === 'forint' ? (
                <button onClick={() => atvalt('forint')}>Ár euróban</button>
            ) : (
                <button onClick={() => atvalt('euro')}>Ár forintban</button>
            )}

            <div className="figures-kontener">
                {legoFigures.map((figure) => (
                    <div
                        key={figure._id}
                        className="lego-figure-kontener">
                        <h3>{figure.magyarNev}</h3>
                        {penznem === 'forint' ? (
                            <p>Ár: {figure.ar} Ft</p>
                        ) : (
                            <p>Ár: {(figure.ar / 377).toFixed(2)} &euro;</p>
                        )}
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
