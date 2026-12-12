# ☕ Nogueira Coffe
 
> Uma pausa com sabor.
 
Site de delivery de uma **cafeteria fictícia**, criado para fins de estudo com HTML, CSS e JavaScript puros.
 
🔗 **[Acesse o projeto online](https://matheuz101.github.io/nogueira-coffe-delivery/)**
 
![Página inicial da Nogueira Coffe](previews/hero-desktop.png)
 
## ✨ Funcionalidades
 
- **Página inicial** com animações de rolagem, vídeo e menu adaptado para celular
- **Cardápio** dividido em salgados e lanches, cafés quentes, bebidas geladas e bebidas alternativas
- **Busca de produtos** e janela com os detalhes de cada item
- **Carrinho** com controle de quantidade e total, salvo no navegador
- **Endereço de entrega** salvo durante a sessão
- **Exportação dos pedidos** finalizados em um arquivo JSON
- **Meus pedidos**, com recibo e opção de pedir novamente
- **Acompanhamento de entrega** com o andamento do pedido
- Telas de **login**, **cadastro** e **perfil**
 
## 📸 Telas
 
| Carrinho | Recibo |
|---|---|
| ![Carrinho](previews/principal-carrinho-desktop.png) | ![Recibo do pedido](previews/pedidos-recibo-desktop.png) |
 
| Acompanhamento de entrega | Versão mobile |
|---|---|
| ![Acompanhamento de entrega](previews/rastreador-desktop.png) | <img src="previews/hero-mobile.png" alt="Página inicial no celular" width="250"> |
 
## 🛠️ Tecnologias
 
- HTML5
- CSS3 (Grid, Flexbox, variáveis e media queries)
- JavaScript (sem frameworks)
- `localStorage` e `sessionStorage`
- [Lenis](https://github.com/darkroomengineering/lenis) para rolagem suave
- Fontes Anton, Inter e Just Me Again Down Here
 
## 📁 Estrutura
 
```
nogueira-coffe-delivery/
├── index.html          # Página inicial
├── style.css
├── script.js
├── pages/
│   ├── principal/      # Cardápio e carrinho
│   ├── pedidos/        # Histórico e entregas
│   ├── perfil/
│   ├── loginSignup/    # Login
│   └── signup/         # Cadastro
├── imgs/
├── fonts/
├── vendor/             # Lenis
└── previews/           # Capturas de tela
```
 
## 🚀 Como executar
 
Não é preciso instalar dependências.
 
```bash
git clone https://github.com/matheuz101/nogueira-coffe-delivery.git
cd nogueira-coffe-delivery
```
 
Depois, abra o `index.html` no navegador ou use a extensão **Live Server** do VS Code.
 
## ⚠️ Limitações
 
Este é um projeto apenas de front-end:
 
- Não há pagamentos nem pedidos reais.
- O login é simulado e não valida uma conta.
- O cadastro depende de uma API que ainda não foi implementada.
- O histórico e o rastreamento exibem dados de exemplo.
 
## 👨‍💻 Autor
 
**Matheus Augusto Alves Ramos**, estudante de Tecnologia da Informação no COTEMIG.
 
[GitHub](https://github.com/matheuz101)
 
