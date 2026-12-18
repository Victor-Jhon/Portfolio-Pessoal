# Contexto do projeto para futuras IAs

Este documento registra a estrutura, as decisões e as restrições importantes do portfólio de Victor Jhon. Leia-o antes de editar o site.

## Objetivo

Manter um portfólio pessoal público, responsivo e bilíngue que apresente Victor, sua trajetória em QA e suporte técnico, o projeto QA Hub e seus canais profissionais.

## Arquitetura

Este é um site estático, sem framework, pacote npm, processo de build ou bibliotecas JavaScript. Os arquivos devem continuar funcionando diretamente em hospedagem estática.

- `index.html`: estrutura, textos iniciais em português, navegação, links externos, contato e referências às imagens.
- `styles.css`: estilos principais, componentes, layout e breakpoints responsivos.
- `enhancements.css`: tratamento visual do retrato e das capturas do QA Hub, botões de contato e links sociais.
- `theme.css`: paleta final e ajustes visuais. A intenção aprovada é sóbria: grafite, verde-musgo e pequenos acentos de cobre; manter os azuis originais dentro das capturas reais do QA Hub.
- `script.js`: tradução PT/EN e persistência da preferência de idioma em `localStorage`.
- `.dev-server.cjs`: servidor de desenvolvimento simples, vinculado somente a `127.0.0.1:4173`.
- `assets/victor-jhon.png`: foto pessoal fornecida por Victor para a abertura. Exibi-la como retrato moderado, sem ocupar toda a tela.
- `assets/qa-hub-landing.png` e `assets/qa-hub-dashboard.png`: capturas fornecidas por Victor do projeto real QA Hub. Mantê-las na seção de projetos e preservar os links que permitem abrir as imagens em tamanho maior.

## Regras de conteúdo

- Não inventar empresas, cargos, datas, formação, certificações, métricas ou resultados. Se um detalhe biográfico novo não estiver nos arquivos ou não for fornecido por Victor, deixar de fora e perguntar quando for necessário.
- Preservar o nome “Victor Jhon”, os links pessoais e o CTA do WhatsApp configurado em `index.html`.
- O projeto em destaque chama-se “QA Hub”; sua página pública é `https://qahub-app.vercel.app/`.
- Não trocar as capturas azuis reais do QA Hub por mockups ou imagens genéricas.
- Manter a foto pessoal de tamanho moderado e com `alt` descritivo.

## Regras de tradução

- A tradução fica no objeto `translations` de `script.js`, com os idiomas `pt` e `en`.
- Ao adicionar ou alterar um elemento com `data-i18n`, atualizar as duas traduções.
- `setLanguage()` usa `innerHTML` porque alguns textos de apresentação incluem `<em>` e `<br />`; manter os valores dessas traduções como conteúdo confiável do próprio projeto, nunca inserir texto externo sem sanitização.
- Para texto alternativo de imagem, usar `data-i18n-alt` e manter a respectiva chave nos dois idiomas.
- A preferência fica salva na chave `portfolio-language` do `localStorage`.

## Manutenção visual

- Carregamento de CSS no HTML: `styles.css`, depois `enhancements.css`, depois `theme.css`. A ordem importa, pois os dois últimos sobrescrevem alguns estilos principais.
- A paleta aprovada é grafite e cinza quente com verde-musgo e detalhes discretos em cobre. Evitar voltar ao verde pastel dominante ou aplicar azul a toda a identidade visual.
- Preservar legibilidade, foco visível, estados de hover e layout móvel.
- As imagens reais do QA Hub têm interface azul-escura; esse azul é parte do projeto e pode permanecer dentro da apresentação do QA Hub.

## Desenvolvimento local

Na raiz do projeto, executar `node .dev-server.cjs` e abrir <http://127.0.0.1:4173/>. Não há etapa de instalação de dependências.

## Publicação

Os arquivos são compatíveis com hospedagem estática. Manter `index.html` na raiz publicada e incluir a pasta `assets/` e os três arquivos CSS/JS. Este diretório já foi inicializado como repositório Git na branch `main` e possui um commit inicial. Antes do primeiro envio, conectar um repositório remoto do GitHub de Victor; a sessão que preparou este projeto não tinha uma conta GitHub autenticada nem um remoto configurado.
