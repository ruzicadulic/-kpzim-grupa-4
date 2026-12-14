
import py5
import math
import random
import colorsys

# ====== BOŽIĆNI TEKST ======
NASLOV = "SRETAN BOŽIĆ!"
PODNASLOV = "Neka vam blagdani budu ispunjeni srećom, ljubavlju i veseljem!"

W, H = 600, 848
VISINA_TEKSTA = 170
VISINA_PODA = 90

SEED = 1
DIZAJN = None
FONT = None


# ====== POMOĆNE FUNKCIJE ======
def hsv(h, s, v):
    r, g, b = colorsys.hsv_to_rgb(h % 1.0, s, v)
    return (int(r * 255), int(g * 255), int(b * 255))


def tamnije(boja, k=40):
    return tuple(max(0, c - k) for c in boja)


# ====== CRTANJE ZVIJEZDE ======
def nacrtaj_zvijezdu(sx, sy, vanjski, unutarnji):
    py5.fill(255, 215, 0)
    py5.stroke(180, 120, 0)
    py5.stroke_weight(2)
    py5.begin_shape()

    for i in range(10):
        kut = -math.pi / 2 + i * math.pi / 5
        radij = vanjski if i % 2 == 0 else unutarnji
        py5.vertex(
            sx + math.cos(kut) * radij,
            sy + math.sin(kut) * radij
        )

    py5.end_shape(py5.CLOSE)


# ====== CRTANJE BORA ======
def nacrtaj_drvo(cx, baza_y, s, zelene, kuglice):
    py5.push_matrix()
    py5.translate(cx, baza_y)
    py5.scale(s)

    # Deblo
    py5.fill(120, 70, 30)
    py5.no_stroke()
    py5.rect(-30, -80, 60, 80)

    # Krošnja
    py5.stroke_weight(3)

    trokuti = [
        (0, -240, -150, -30, 150, -30),
        (0, -320, -120, -120, 120, -120),
        (0, -390, -85, -210, 85, -210),
    ]

    for boja, t in zip(zelene, trokuti):
        py5.stroke(*tamnije(boja, 50))
        py5.fill(*boja)
        py5.triangle(*t)

    # Zvijezda
    nacrtaj_zvijezdu(0, -400, 25, 12)

    # Kuglice
    py5.no_stroke()

    pozicije = [
        (-50, -240, 18),
        (50, -190, 18),
        (-15, -145, 18),
        (75, -90, 18),
        (-75, -85, 18),
        (0, -275, 16)
    ]

    for (x, y, d), boja in zip(pozicije, kuglice):
        py5.fill(*boja)
        py5.ellipse(x, y, d, d)

    py5.pop_matrix()


# ====== CRTANJE POKLONA ======
def poklon(x, y, w, h, boja_kutije, boja_trake):
    py5.no_stroke()

    # Sjena
    py5.fill(0, 0, 0, 40)
    py5.ellipse(x + w / 2, y + h, w * 1.15, 12)

    # Kutija
    py5.fill(*boja_kutije)
    py5.rect(x, y, w, h)

    # Poklopac
    py5.fill(*tamnije(boja_kutije))
    py5.rect(x - 5, y, w + 10, h * 0.2)

    # Traka
    py5.fill(*boja_trake)
    py5.rect(x + w / 2 - w * 0.07, y, w * 0.14, h)

    # Mašna
    py5.ellipse(x + w / 2 - w * 0.15, y - h * 0.08,
                w * 0.28, h * 0.2)
    py5.ellipse(x + w / 2 + w * 0.15, y - h * 0.08,
                w * 0.28, h * 0.2)
    py5.ellipse(x + w / 2, y - h * 0.02,
                w * 0.12, h * 0.1)


# ====== GENERIRANJE DIZAJNA ======
def napravi_dizajn(seed):
    rng = random.Random(seed)
    d = {}

    # Boje
    h_pozadine = rng.random()

    d["pozadina"] = hsv(
        h_pozadine,
        rng.uniform(0.15, 0.35),
        rng.uniform(0.93, 1.0)
    )

    d["pod"] = hsv(
        h_pozadine,
        rng.uniform(0.02, 0.08),
        0.98
    )

    d["boja_teksta"] = hsv(h_pozadine, 0.7, 0.3)

    h_bora = rng.uniform(0.27, 0.45)
    s_bora = rng.uniform(0.75, 0.9)
    v_bora = rng.uniform(0.45, 0.6)

    d["zelene"] = [
        hsv(h_bora, s_bora, v_bora + 0.1 * i)
        for i in range(3)
    ]

    h_kuglica = rng.random()

    d["kuglice"] = [
        hsv(
            h_kuglica + rng.choice([0, 0.33, 0.66])
            + rng.uniform(-0.04, 0.04),
            0.85,
            0.95
        )
        for _ in range(6)
    ]

    # Raspored
    tekst_gore = rng.random() < 0.5

    if tekst_gore:
        d["tekst_y"] = 0
        y0, y1 = VISINA_TEKSTA, H
    else:
        d["tekst_y"] = H - VISINA_TEKSTA
        y0, y1 = 0, H - VISINA_TEKSTA

    d["poda_y"] = y1 - VISINA_PODA
    gy = d["poda_y"]

    d["s"] = min((gy - y0 - 30) / 425, 1.15) * rng.uniform(0.8, 1.0)
    d["baza_y"] = gy + 15

    raspored = rng.choice([
        "sredina_ispod",
        "lijevo_pored",
        "desno_pored"
    ])

    if raspored == "sredina_ispod":
        d["bor_x"] = W / 2
    elif raspored == "lijevo_pored":
        d["bor_x"] = W * 0.32
    else:
        d["bor_x"] = W * 0.68

    # Pokloni
    n = rng.randint(3, 5)
    h0 = rng.random()
    pokloni = []

    for i in range(n):
        w = rng.randint(55, 95)
        h = rng.randint(45, 85)

        boja = hsv(
            h0 + i / n + rng.uniform(-0.04, 0.04),
            rng.uniform(0.6, 0.85),
            rng.uniform(0.75, 0.95)
        )

        traka = rng.choice([
            (255, 215, 0),
            (255, 255, 255),
            hsv(h0 + i / n + 0.5, 0.5, 1.0)
        ])

        if raspored == "sredina_ispod":
            sirina = 110 * d["s"]

            cx = (
                d["bor_x"] - sirina
                + (2 * sirina) * (i + 0.5) / n
                + rng.uniform(-12, 12)
            )

            dno = d["baza_y"] + rng.randint(18, 40)

        else:
            sredina = (
                W * 0.77
                if raspored == "lijevo_pored"
                else W * 0.23
            )

            cx = sredina - 65 + 130 * (i + 0.5) / n + rng.uniform(-8, 8)
            dno = gy + rng.randint(35, 65)

        pokloni.append((
            cx - w / 2,
            dno - h,
            w, h,
            boja,
            traka,
            dno
        ))

    pokloni.sort(key=lambda p: p[6])
    d["pokloni"] = pokloni

    # Snijeg
    d["snijeg"] = [
        (
            rng.uniform(0, W),
            rng.uniform(0, H),
            rng.uniform(2, 5)
        )
        for _ in range(40)
    ]

    return d


# ====== PY5 SETUP ======
def setup():
    global DIZAJN, FONT

    py5.size(W, H)

    FONT = py5.create_font("SansSerif", 48)

    DIZAJN = napravi_dizajn(SEED)


# ====== GLAVNO CRTANJE ======
def draw():
    d = DIZAJN

    py5.background(*d["pozadina"])

    # Snijeg
    py5.no_stroke()
    py5.fill(255, 255, 255, 200)

    for x, y, r in d["snijeg"]:
        py5.ellipse(x, y, r, r)

    # Pod
    py5.fill(*d["pod"])
    py5.rect(0, d["poda_y"], W, VISINA_PODA)

    # Bor
    nacrtaj_drvo(
        d["bor_x"],
        d["baza_y"],
        d["s"],
        d["zelene"],
        d["kuglice"]
    )

    # Pokloni
    for x, y, w, h, boja, traka, _ in d["pokloni"]:
        poklon(x, y, w, h, boja, traka)

    # ====== BOŽIĆNI TEKST ======
    ty = d["tekst_y"]

    # Bijela podloga
    py5.no_stroke()
    py5.fill(255, 255, 255, 220)
    py5.rect(30, ty + 20, W - 60, VISINA_TEKSTA - 40, 20)

    # Naslov
    py5.fill(180, 0, 0)
    py5.text_font(FONT)
    py5.text_align(py5.CENTER, py5.CENTER)
    py5.text_size(42)
    py5.text(NASLOV, W / 2, ty + 65)

    # Podnaslov
    py5.fill(0, 100, 40)
    py5.text_size(18)
    py5.text(
        PODNASLOV,
        40,
        ty + 95,
        W - 80,
        55
    )


# ====== TIPKE ======
def key_pressed():
    global SEED, DIZAJN

    if py5.key in ('\n', '\r', ' '):
        SEED += 1
        DIZAJN = napravi_dizajn(SEED)

    elif py5.key == 's':
        py5.save_frame("poklon_####.png")


# ====== POKRETANJE ======
py5.run_sketch()
