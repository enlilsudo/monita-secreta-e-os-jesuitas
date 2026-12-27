# A Pedra e a Sombra — Igreja de Gesù e a História da *Monita Secreta*

Site interativo e dinâmico em página única que explora a arquitetura ilusionista da **Chiesa del Gesù** (Roma) em contraste com a história, a estrutura retórica e a difusão europeia da ***Monita Secreta*** (*Monita privata Societatis Iesu*), célebre falsificação antijesuítica do século XVII.

---

## ✨ Recursos e Seções Interativas

- **Estética *Nocturne* em Fundo Preto Transparente:** Interface escura com superfícies translúcidas em camadas (*glassmorphism*), acentos em latão dourado e tipografia clássica (*EB Garamond*, *Plus Jakarta Sans* e *JetBrains Mono*).
- **1. A Nave Única Tridentina e o Ilusionismo:** Exploração da planta de nave única da Igreja de Gesù (Vignola e Giacomo della Porta) e da ilusão de ótica do afresco *Triunfo do Nome de Jesus*, de Baciccio.
- **2. Simulador da *Macchina Barocca* (17h30):** Controle interativo (slider contínuo e botões de estado: `0%` Estado diurno, `55%` Descida cênica e `100%` Ritual das 17h30) que simula o mecanismo teatral concebido por Andrea Pozzo na Capela de Santo Inácio.
- **3. Anatomia da *Monita Secreta*:** Análise da estrutura de paródia e inversão retórica do panfleto atribuído originalmente a Hieronim Zahorowski (1614) e reexaminado na edição crítica de 2025.
- **4. Trajetória Geográfica e Difusão (D3.js + TopoJSON):** Mapa interativo que acompanha a circulação da obra da Polônia ao Atlântico.
- **5. O Mito do Complô Jesuíta & Quiz de Verificação:** Síntese histórica sobre o uso político da falsificação acompanhada de um quiz interativo de 3 questões.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 & CSS3:** Variáveis CSS, layout responsivo e camadas translúcidas.
- **JavaScript (Vanilla):** Controle de estado da *Macchina Barocca*, navegação fluida e lógica do quiz.
- **D3.js (`v7.9.0`) & TopoJSON (`v3.1.0`):** Renderização do mapa histórico interativo.
- **Lucide Icons:** Iconografia vetorial leve.
- **Google Fonts:** *EB Garamond*, *Plus Jakarta Sans* e *JetBrains Mono*.

---

## 🚀 Como Executar Localmente

Por ser uma aplicação estática em arquivo único (`index.html`), não há necessidade de etapas de build ou instalação de dependências:

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd seu-repositorio
   ```
3. Abra o arquivo `index.html` diretamente no navegador ou sirva com um servidor local (recomendado para o carregamento fluido dos dados geográficos):
   ```bash
   npx serve .
   # ou
   python3 -m http.server 8000
   ```

---

## 📚 Fontes e Referências do Projeto

- **Chiesa del Gesù (Roma):** História oficial da igreja-mãe da Companhia de Jesus, arquitetura tridentina, afrescos de Baciccio e a *Macchina Barocca* de Andrea Pozzo.
- ***Monita privata (secreta) Societatis Iesu*:** Edição histórica (*monitoriasecreta00zaho.pdf*), análise historiográfica da falsificação (*alicereferencia,+AS+MONITA+SECRETA.pdf*) e síntese da edição crítica de 2025 (Maryks, Awianowicz e Grześkowiak).

---

## 📄 Licença

Projeto de caráter histórico e educacional. Consulte o arquivo `LICENSE` caso adicione uma licença específica ao repositório.
