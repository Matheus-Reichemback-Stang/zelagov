# Zela Gov: painel da central de zeladoria

Protótipo do painel usado pela equipe central da prefeitura para receber os relatos que os cidadãos enviam pelo WhatsApp, priorizar por gravidade e região e encaminhar cada chamado ao órgão responsável (Obras, Meio Ambiente, Defesa Civil). O chamado só fecha quando o cidadão confirma que o problema foi resolvido.

Cidade piloto: Francisco Beltrão (PR), dividida nas regiões Norte, Sul, Leste e Oeste.

> Protótipo de demonstração: dados, endereços, fotos e IA são simulados. Os bairros no mapa são reais.

## O que tem no painel

- Faixa de emergência com contagem regressiva do prazo de 4 horas
- Números do momento: abertos, emergências, a encaminhar, com os órgãos, fora do prazo, aguardando cidadão e resolvidos
- Chamados por órgão responsável
- Indicadores: tempo de triagem, qualidade dos registros e tempo de atendimento
- Mapa de calor de Francisco Beltrão com ranking por região e pontos quentes por bairro
- Fila de chamados com busca, filtros e ordenação
- Detalhe do chamado: foto, validação da IA, encaminhamento ao órgão, foto do conserto, confirmação do cidadão e conversa no WhatsApp
- Botão para simular um relato chegando pelo WhatsApp
- Modo claro e escuro
- Funciona em PC, notebook, tablet e celular

## Como publicar no GitHub Pages

1. Crie um repositório público no GitHub (por exemplo, `zela-gov`).
2. Clique em **Add file > Upload files**, arraste o `index.html` e este `README.md` e clique em **Commit changes**.
3. Vá em **Settings > Pages**.
4. Em **Build and deployment**, escolha **Source: Deploy from a branch**, branch **main** e pasta **/ (root)**. Clique em **Save**.
5. Aguarde um ou dois minutos e recarregue a página de Settings > Pages. O endereço aparece no topo, no formato:
   `https://SEU-USUARIO.github.io/zela-gov/`

## Rodar no computador

Basta abrir o `index.html` no navegador. Não precisa instalar nada.

## Tecnologia

Um único arquivo HTML com CSS e JavaScript puros, sem dependências. As fontes (IBM Plex Sans) vêm do Google Fonts; sem internet, o navegador usa uma fonte do sistema.

## Equipe

Matheus Strach Renk, Gabriel Asafe Faedo Metzler, João Pedro Martins, Matheus Reichemback Stang e Nicolas Bueno. Estudantes de ADS de Francisco Beltrão, Ideathon Manutenção Urbana.
