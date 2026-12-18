# LevelUp

[English](README.md) · Kurmancî

## Danasîn

LevelUp platformeke profesyonel a analîza CVyan e ku CVyan bi modelên zimanî yên pêşketî dinirxîne.
Ew nirxandineke birêkûpêk, objektîf û pirzimanî ya ezmûn, jêhatî û potansiyela kariyerê ya berendamekî pêşkêş dike.
Sîstem di gelek pîvanan de têgihîştinên zelal dide, alîkariya profesyonelan dike ku cihê xwe yê niha û derfetên xwe yên mezinbûnê fêm bikin.

## Taybetmendî

- **Barkirina CVya PDFê:** Bikarhêner dikarin CVyên xwe bi hêsanî di formata PDFê de bar bikin.
- **Piştgiriya pirzimanî:** Raporên analîzê bi Îngilîzî, Almanî, Fransî, Îtalî, Rûsî, Tirkî û Spanî hene.
- **Naskirina ziman:** Zimanê serdest ê naveroka CVyê nas dike.
- **Lihevhatina qada kariyerê:** Qadên kariyerê yên herî jor bi puan û hincetan diyar dike.
- **Nirxandina jêhatiyan:** Jêhatiyên bingehîn û veguhêzbar bi çavdêriyên berfireh puan dike.
- **Têgihîştinên stratejîk:** Rêça profesyonel, guncaviya ji bo rolan û qadên mezinbûnê yên muhtemel kurt dike.
- **Pêşniyarên pêşketinê:** Ji bo baştirkirina jêhatî û kariyerê pêşniyarên armanckirî dide.
- **Jêhatiyên kêm û nelihevhatina ezmûnê:** Jêhatiyên qels an tunebûyî û nelihevhatinan derdixe pêş.
- **Berhevkirina bi pîvanan re:** Profîlê bi standardên profesyonel ên cîhanî re dide ber hev.
- **Kurteya giştî:** Encaman di puana giştî, xalên xurt û qadên baştirkirinê de kom dike.
- **Derana JSONê ya birêkûpêk:** Encamên analîzê yên paqij û parsekirbar.
- **Navrûya bikarhêner-dost:** Navrû, ku bi Streamlitê hatiye avakirin, bikaranîneke hêsan û xwezayî pêşkêş dike.

## Sazkirin

1. Depoyê clone bike:

   ```bash
   git clone <repository-url>
   cd LevelUp
   ```

2. Girêdayiyan saz bike (bi uv an pip tê pêşniyarkirin):

   ```bash
   # Option 1: use uv
   uv sync
   
   # Option 2: use pip
   pip install -e .[dev]
   ```

   An jî bi `requirements.txt` (kevn):

   ```bash
   pip install -r requirements.txt
   ```

3. Di koka projeyê de pelekî `.env` çêke û mifteya xwe ya Gemini APIyê lê zêde bike:

   ```bash
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

## Bikaranîn

1. Sepanê bixebitîne:

   ```bash
   streamlit run levelup/app.py
   ```

2. CVya xwe di formata PDFê de bar bike.

3. Zimanê ku tu ji bo rapora analîzê dixwazî hilbijêre.

4. Li "Analyze Resume" bitikîne û li benda analîza berfireh bimîne.

5. Encamên berfireh binirxîne, di nav de:
   - Puanên guncaviya qada kariyerê
   - Nirxandina jêhatiyan
   - Têgihîştinên stratejîk
   - Pêşniyarên pêşketinê
   - Kurteya giştî bi nirxandina potansiyela jêhatiyê

## Pêşdebirin

Berî commitkirinê kontrolên kodê bixebitîne:

```bash
uv run ruff check .
uv run mypy .
pytest -q
```

## Beşdarî

Beşdariyên te dê alîkariya me bikin ku em vê projeyê baştir bikin. Ji kerema xwe ji bo raporên bugan an daxwazên taybetmendiyan issueyên GitHubê bi kar bîne.
