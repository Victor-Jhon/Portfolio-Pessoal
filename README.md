# Portfólio — Victor Jhon

Portfólio pessoal de Victor Jhon, profissional de QA e tecnologia. O site apresenta sua trajetória, o projeto QA Hub, links profissionais e formas de contato em uma interface responsiva, com conteúdo em português e inglês.

## Sobre o projeto

O portfólio foi criado como um site estático e leve, sem framework ou etapa de compilação. A identidade visual combina fundo neutro, grafite, verde-musgo e detalhes em cobre. O retrato de Victor aparece na abertura, enquanto as capturas reais do QA Hub ficam na seção de projetos.

## O que o site apresenta

- Página inicial com apresentação pessoal e foto de Victor.
- Biografia com foco em QA, suporte técnico e aprendizado prático.
- Projeto QA Hub, com capturas reais da página inicial e do dashboard. As imagens podem ser abertas em tamanho maior.
- Linha do tempo da jornada em QA e desenvolvimento.
- Links para LinkedIn, GitHub, Instagram, QA Hub e WhatsApp.
- Alternância entre português e inglês, com idioma salvo no navegador.
- Layout adaptado para telas grandes e dispositivos móveis.

## Tecnologias

- HTML5 semântico
- CSS3 responsivo
- JavaScript sem dependências
- Node.js para servir os arquivos localmente
- Fontes Manrope e DM Mono via Google Fonts

## Executar localmente

É necessário ter Node.js instalado. Na pasta do projeto, execute:

```bash
node .dev-server.cjs
```

Depois, abra <http://127.0.0.1:4173/> no navegador. O servidor local usa apenas recursos nativos do Node.js e fica disponível somente no próprio computador.

## Estrutura de arquivos

```text
.
├── index.html                 # Estrutura e conteúdo do site
├── styles.css                 # Layout, componentes e responsividade
├── enhancements.css           # Estilos de chamadas para ação e imagens
├── theme.css                  # Paleta final: grafite, verde-musgo e cobre
├── script.js                  # Tradução PT/EN e idioma salvo no navegador
├── .dev-server.cjs             # Servidor HTTP local para desenvolvimento
├── AI_CONTEXT.md               # Orientações de contexto para futuras IAs
└── assets/
    ├── victor-jhon.png         # Retrato usado na abertura
    ├── qa-hub-landing.png      # Captura real da página inicial do QA Hub
    └── qa-hub-dashboard.png    # Captura real do dashboard do QA Hub
```

## Links

- [LinkedIn](https://www.linkedin.com/in/victor-jhon)
- [GitHub](https://github.com/Victor-Jhon)
- [Instagram](https://www.instagram.com/victorjhon_/)
- [QA Hub — projeto online](https://qahub-app.vercel.app/)
- [Contato pelo WhatsApp](https://wa.me/5531975208688?text=Ol%C3%A1%2C%20tive%20acesso%20ao%20seu%20portf%C3%B3lio%20e%20queria%20saber%20mais%20algumas%20informa%C3%A7%C3%B5es%20sobre%20voc%C3%AA!%20Est%C3%A1%20dispon%C3%ADvel%20para%20conversar%20agora%3F)

## Publicação

Como o site é estático, pode ser hospedado no GitHub Pages ou em serviços de hospedagem estática. Para GitHub Pages, publique os arquivos deste diretório na branch principal e selecione a pasta raiz como origem nas configurações do Pages. Os caminhos de imagens e estilos são relativos e permanecem organizados na pasta `assets/`.

## Atualizações de conteúdo

- Edite a estrutura e os links em `index.html`.
- Mantenha as traduções correspondentes em português e inglês em `script.js`.
- Atualize estilos gerais em `styles.css`; chamadas para ação e estilos do retrato/capturas ficam em `enhancements.css`; a paleta fica em `theme.css`.
- Substitua as imagens mantendo os nomes usados em `assets/`, ou atualize os caminhos no HTML.

Consulte [AI_CONTEXT.md](AI_CONTEXT.md) antes de fazer alterações assistidas por IA.
