# Engenharia MS Geradores – Carenagens e Tanques

Ferramenta web (arquivo único `index.html`, sem dependências) para gerar as peças de corte e dobra das carenagens de grupos geradores, seguindo a **ITE-002 Rev.01**.

## Tela inicial
Escolha entre **Carenagens** ou **Tanques**. O botão "← Início" volta para a escolha. Atalhos: `#carenagens` e `#tanques` no fim do endereço.

## Carenagens
- Canoa · sem atenuador · exaustão para cima

## Tanques
- Chapa galvanizada, em bandejas (laterais + centrais + tampa) ou monobloco, com planificação e plano de corte nas chapas disponíveis

## Abas
1. **Informações** – dados do selo, medidas da carenagem, verificações da ITE-002, lista de peças com blank e peso aproximados.
2. **Desenho DXF / AutoCAD** – prévia em fundo preto, camadas com cores ACI, zoom/pan.
3. **Prévia de impressão** – folhas A4/A3 com moldura e selo; escolha das peças que saem na impressão.

## Exportação
- **PDF** (A4 ou A3 paisagem)
- **DXF** R12 (ANSI 1252), camadas PECA, COTA, TEXTO, MAT, VISTA, EIXO, MOLDURA, SELO
- **DWG**: abrir o DXF no AutoCAD e "Salvar como DWG", ou converter no ODA File Converter

## Uso
Abra `index.html` no navegador. Para publicar, ative o GitHub Pages na branch `main`.
