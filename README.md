# Avaliação de Risco Cirúrgico

Aplicativo para **avaliação de risco cirúrgico cardiovascular perioperatório**, calculando
**RCRI / Índice de Lee**, **AUB-HAS2** e **classificação ASA**, com geração de laudo
estruturado para prontuário e documento em PDF.

> ⚕️ **Aviso:** ferramenta de **apoio à decisão clínica**. Não substitui o julgamento
> médico individualizado nem as diretrizes institucionais vigentes.

---

## 🔒 Funciona 100% offline — sem internet

Este é um requisito central do projeto (segurança institucional):

- **Nenhum dado do paciente sai do dispositivo.** Não há servidor, banco de dados, analytics
  ou qualquer chamada de rede. Todo o cálculo é feito localmente no navegador.
- A `Content-Security-Policy` aplica `connect-src 'none'`, **bloqueando tecnicamente**
  qualquer conexão externa — mesmo que algum código tentasse fazê-la.
- Após a primeira abertura, um *service worker* guarda o app em cache e ele passa a abrir
  **sem qualquer conexão**, como um aplicativo instalado.
- Os dados **não são persistidos**: ao fechar ou clicar em *“Novo paciente”*, tudo é apagado
  (importante em computadores compartilhados).

---

## 💻📱 Como instalar (desktop, iOS e Android)

É um **PWA (Progressive Web App)**: instala como aplicativo nativo, sem lojas de aplicativos.

### Opção A — Uso 100% local (sem nenhum servidor)
Basta abrir o arquivo **`index.html`** com um navegador (Chrome, Edge, Firefox, Safari).
Funciona de pen drive, pasta de rede ou disco local. Ideal para máquinas sem internet.
> Observação: aberto via `file://`, o atalho de cópia usa um método alternativo automático;
> a instalação como app (ícone na área de trabalho) requer a Opção B.

### Opção B — Servido (recomendado para instalar como app)
Hospede a pasta em um servidor HTTPS (ex.: **Netlify**, ou um servidor interno da instituição).

- **Desktop (Chrome / Edge):** abra o endereço → ícone de **instalar** na barra de endereços
  (ou menu ⋮ → *Instalar Risco Cirúrgico*). Vira um app com janela própria e ícone.
- **Android (Chrome):** menu ⋮ → *Adicionar à tela inicial* / *Instalar app*.
- **iOS / iPadOS (Safari):** botão *Compartilhar* → *Adicionar à Tela de Início*.

Depois de instalado, abre e funciona **offline**.

---

## 🚀 Deploy no Netlify

O repositório já está pronto para deploy estático (sem build):

1. Conecte o repositório no Netlify (ou arraste a pasta em *Deploys → Drag and drop*).
2. O `netlify.toml` cuida de tudo: `publish = "."`, sem comando de build, e aplica os
   cabeçalhos de segurança (CSP sem rede, anti-iframe, sem rastreamento).

Para um servidor interno simples, qualquer servidor de arquivos estáticos serve
(ex.: `python3 -m http.server` para testes locais).

---

## 🧭 Fluxo de uso

1. **Procedimento** — dados, urgência, risco cirúrgico inerente, medicações e alergias.
2. **História CV** — sintomas, condições conhecidas, NYHA e fatores de risco.
3. **Capacidade funcional** — METs, biomarcadores (BNP/NT-proBNP, troponina, Hgb, FEVE) e exames.
4. **Exame físico** — sinais vitais, ritmo, sopros, sinais de IC, pulsos e condições ativas.
5. **RCRI / ASA** — escores calculados automaticamente (Lee, AUB-HAS2) e classificação ASA.
6. **Conclusão** — estratificação final, condutas, laudo para prontuário e documento/PDF.

---

## 🩺 Lógica clínica

- **RCRI / Índice de Lee (1999):** 1 ponto para DAC, IC, doença cerebrovascular,
  DM insulino-dependente, DRC (Cr ≥ 2,0) e cirurgia de risco elevado.
- **AUB-HAS2 (Dakik et al., 2019):** história cardíaca, sintomas (angina/dispneia),
  idade ≥ 75, anemia (Hgb < 12), cirurgia vascular e cirurgia de emergência.
- **ASA:** estado físico geral (estratificação anestésica).
- **Síntese da conclusão:** adota o **maior risco** entre os escores validados e os
  modificadores clínicos (capacidade funcional < 4 METs, biomarcadores natriuréticos
  elevados — BNP ≥ 92 ou NT-proBNP ≥ 300) e prioriza **condições ativas** (SCA, IC
  descompensada, arritmia significativa, valvopatia grave) como gatilho de adiamento.
  As fórmulas dos escores **não foram alteradas** — apenas a conclusão passou a integrá-los,
  alinhada à Diretriz Brasileira de Avaliação Cardiovascular Perioperatória (SBC 2024).

---

## 🔧 Revisão do código (a partir da versão v9)

Correções e melhorias aplicadas nesta versão:

1. **Bug crítico (documento/PDF quebrado):** em `abrirDocumento()`, as variáveis
   `condutas` e `examesRec` eram usadas no template do documento **antes** de serem
   declaradas (`const` em *temporal dead zone*), lançando `ReferenceError` e impedindo a
   geração do documento. As declarações foram movidas para antes do uso.
2. **`init()` nunca era chamado:** a data da avaliação e o cabeçalho não eram preenchidos
   ao abrir o app. Agora `init()` é executado na inicialização.
3. **Cópia para a área de transferência mais robusta:** `navigator.clipboard` só funciona
   em contexto seguro; foi adicionado um *fallback* (`execCommand`) para que a cópia
   funcione também offline / via `file://`. Removido o uso de `event` global.
4. **Conclusão clínica integrada:** o AUB-HAS2, a capacidade funcional e os biomarcadores
   passaram a influenciar a estratificação final (antes baseada só no RCRI).
5. **Empacotamento como app offline (PWA):** manifest, service worker, ícones e cabeçalhos
   de segurança, permitindo instalação em desktop/iOS/Android e uso sem internet.

---

## 📁 Estrutura

```
index.html              App (interface + lógica, autossuficiente)
manifest.webmanifest    Metadados do PWA
service-worker.js       Cache offline
favicon.svg             Ícone vetorial
icons/                  Ícones PNG (192, 512, maskable, apple-touch)
netlify.toml            Deploy + cabeçalhos de segurança
```
