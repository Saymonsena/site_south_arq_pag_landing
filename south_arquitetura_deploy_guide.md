# Guia de Deploy - Site South Arquitetura

## 📁 Arquivos do Site
O site está localizado em: `/home/ubuntu/south-arquitetura-site/`

### Arquivo Principal
- `index.html` - Página principal completa do site

## 🚀 Opções de Deploy

### Opção 1: Hospedagem Tradicional (Recomendada)
Para conectar ao seu domínio `studiosouth.arq.br`, você pode usar:

#### Provedores Recomendados:
1. **Hostinger** - R$ 6,99/mês
2. **Hostgator** - R$ 12,99/mês  
3. **Locaweb** - R$ 15,90/mês
4. **UOL Host** - R$ 8,90/mês

#### Passos para Deploy:
1. Contrate um plano de hospedagem
2. Acesse o painel de controle (cPanel)
3. Vá em "Gerenciador de Arquivos"
4. Navegue até a pasta `public_html`
5. Faça upload do arquivo `index.html`
6. Configure o domínio `studiosouth.arq.br` para apontar para a hospedagem

### Opção 2: Netlify (Gratuito)
1. Acesse [netlify.com](https://netlify.com)
2. Faça upload da pasta do site
3. Configure domínio customizado
4. Aponte DNS do `studiosouth.arq.br` para Netlify

### Opção 3: Vercel (Gratuito)
1. Acesse [vercel.com](https://vercel.com)
2. Conecte com GitHub ou faça upload direto
3. Configure domínio customizado
4. Aponte DNS do `studiosouth.arq.br` para Vercel

## 🌐 Configuração do Domínio

### DNS Settings (Para qualquer provedor)
Configure os seguintes registros DNS:

```
Tipo: A
Nome: @
Valor: [IP do servidor de hospedagem]

Tipo: CNAME  
Nome: www
Valor: studiosouth.arq.br
```

### Para Netlify:
```
Tipo: CNAME
Nome: @
Valor: [seu-site].netlify.app

Tipo: CNAME
Nome: www  
Valor: [seu-site].netlify.app
```

### Para Vercel:
```
Tipo: CNAME
Nome: @
Valor: cname.vercel-dns.com

Tipo: CNAME
Nome: www
Valor: cname.vercel-dns.com
```

## 📧 Configuração de E-mail

### Para o e-mail contato.southarq@outlook.com
O formulário do site já está configurado para enviar via WhatsApp, mas você pode também:

1. **Configurar e-mail profissional**: contato@studiosouth.arq.br
2. **Usar Google Workspace**: R$ 30/mês por usuário
3. **Usar Zoho Mail**: Gratuito para 1 usuário

## 📱 Funcionalidades Implementadas

### ✅ Formulário de Contato
- Conecta diretamente ao WhatsApp (48) 99968-8404
- Campos: Nome, E-mail, Telefone, Serviço, Mensagem
- Validação automática

### ✅ Integração Instagram
- Link para @south.arquitetura
- Seção dedicada para posts
- Botão "Seguir" destacado

### ✅ SEO Otimizado
- Meta tags configuradas
- Título: "South Arquitetura - Especialistas em PPCI e Projetos Arquitetônicos"
- Descrição otimizada para buscadores
- Estrutura semântica HTML5

### ✅ Design Responsivo
- Funciona em desktop, tablet e mobile
- Menu adaptativo
- Imagens otimizadas

## 🔧 Manutenção e Atualizações

### Para Atualizar Conteúdo:
1. Edite o arquivo `index.html`
2. Faça upload da versão atualizada
3. Limpe cache do navegador

### Para Adicionar Imagens:
1. Crie pasta `images/` no servidor
2. Faça upload das imagens
3. Atualize os caminhos no HTML

### Para Integração Real do Instagram:
1. Use Instagram Basic Display API
2. Ou plugins como Elfsight Instagram Feed
3. Substitua os placeholders atuais

## 📊 Analytics e Monitoramento

### Google Analytics (Recomendado):
Adicione este código antes do `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Google Search Console:
1. Adicione o site no Search Console
2. Verifique propriedade via HTML tag
3. Envie sitemap.xml

## 💡 Próximos Passos Recomendados

1. **Deploy Imediato**: Escolha uma opção de hospedagem
2. **Configuração DNS**: Aponte o domínio para a hospedagem
3. **Teste Final**: Verifique funcionamento em produção
4. **Analytics**: Configure Google Analytics
5. **Backup**: Mantenha cópia dos arquivos
6. **Atualizações**: Adicione conteúdo real (imagens de projetos)

## 📞 Suporte

Se precisar de ajuda com o deploy ou configurações, entre em contato. O site está pronto e otimizado para começar a gerar leads imediatamente!

