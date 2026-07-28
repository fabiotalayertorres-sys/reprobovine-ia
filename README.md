# 🧬 ReproBovine IA

**App React Native / Expo para médicos veterinários especializados em reprodução bovina.**

Transforma planilhas Excel com dados reprodutivos em relatórios completos com inteligência artificial — comparativo entre fazendas, ranking de inseminadores, ranking de touros, taxa por protocolo IATF, projeção de partos e alertas inteligentes.

## 📲 Funcionalidades

- **📤 Upload de planilhas** — Importa arquivos .xlsx, .xls e .csv com dados de IATF
- **🤖 Processamento com IA** — Extrai registros, calcula taxas e gera rankings automaticamente
- **🏆 Comparativo entre fazendas** — Visualize o desempenho de cada propriedade
- **👨‍🌾 Ranking de inseminadores** — Identifique os melhores profissionais
- **🐂 Ranking de touros/sêmen** — Avalie o desempenho genético
- **🔬 Taxa por protocolo IATF** — Compare a eficácia de cada protocolo hormonal
- **📈 Evolução mensal** — Gráfico da taxa de concepção ao longo do tempo
- **🐄 Projeção de partos** — Distribuição mensal dos partos projetados
- **⚠️ Alertas inteligentes** — IA detecta vacas com repetição de cio e quedas de desempenho
- **📄 Exportação em PDF** — Relatório profissional para compartilhar com fazendas
- **⚙️ Configurações personalizadas** — Identificação do veterinário e metas

## 🛠️ Tecnologias

- [Expo SDK 51](https://expo.dev)
- [React Native](https://reactnative.dev)
- [React Navigation](https://reactnavigation.org) — Navegação por abas
- [React Native Chart Kit](https://github.com/indiespirit/react-native-chart-kit) — Gráficos interativos
- [SheetJS (xlsx)](https://sheetjs.com) — Leitura de planilhas Excel
- [Expo Print + Sharing](https://docs.expo.dev/versions/latest/sdk/print/) — Exportação de PDF
- [AsyncStorage](https://react-native-async-storage.github.io/async-storage/) — Armazenamento local

## 🚀 Como rodar

### Pré-requisitos

- Node.js 18+
- Expo CLI (`npm install -g expo-cli`)
- App **Expo Go** no celular (Android ou iOS)

### Passos
```bash
# Clone o repositório
git clone https://github.com/SEU_USUARIO/reprobovine-ia.git
cd reprobovine-ia

# Instale as dependências
npm install

# Rode o app
npx expo start
