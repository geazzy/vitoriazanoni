# Dra. Vitória Zanoni

Site estático da Dra. Vitória Bernardino Zanoni, cirurgiã-dentista (CRO-PR 34548), com atendimento na Clínica Ideal, em Campo Mourão — PR. A primeira dobra funciona como uma página de links: foto, nome e botões de WhatsApp. Abaixo, tratamentos, apresentação, perguntas frequentes e mapa, para busca local.

Domínio previsto: `https://vitoriazanoni.com.br/`

## Ver no computador

Na pasta do projeto:

```bash
python3 -m http.server 8741
```

Abra `http://127.0.0.1:8741`.

## O que ainda precisa ser preenchido

Busque estes marcadores no `index.html`:

| Marcador | Onde | O que fazer |
| --- | --- | --- |
| `FOTO` | foto do hero | Trocar o arquivo, não o texto |
| `E-MAIL` | rodapé | Incluir o e-mail quando existir |
| `HORÁRIOS` | seção Localização e JSON-LD | Colocar só o horário em que ela atende |
| `GOOGLE` | botão comentado e `sameAs` | Colar o link do perfil certo |
| `DOMÍNIO` | comentário no `<head>` | Já está `vitoriazanoni.com.br` |

O horário público da Clínica Ideal não foi usado de propósito. Ela atende em sala no local e o horário dela pode ser outro. Enquanto isso, a página diz que o atendimento é com hora marcada.

O botão de avaliações do Google fica oculto até existir o link certo. Não aponte esse botão para o perfil de outra pessoa ou para a ficha da clínica se as avaliações não forem dela.

### Foto

Substitua `assets/dra-vitoria.webp` por uma foto quadrada, no mínimo 800×800, de preferência até 150 KB. O site corta a imagem em círculo: deixe o rosto no centro. Uma forma simples de gerar o WebP é o [Squoosh](https://squoosh.app/).

O texto alternativo já descreve a Dra. Vitória. Só altere se a imagem deixar de ser o retrato dela.

A imagem de compartilhamento (WhatsApp e Instagram) é `assets/og-cover.jpg`, em 1200×630. Troque o arquivo se quiser a foto nesse cartão e mantenha o mesmo nome.

Enquanto a foto não entra, o site mostra um monograma VZ no vinho da identidade.

### E-mail

No rodapé, no comentário `E-MAIL`, acrescente por exemplo:

```html
<a href="mailto:contato@vitoriazanoni.com.br">contato@vitoriazanoni.com.br</a>
```

No JSON-LD do tipo `Dentist`, pode entrar também `"email": "contato@vitoriazanoni.com.br"`.

### Horários

Troque o parágrafo `#horarios`. Exemplo de texto visível: `Segunda a sexta, das 08h às 18h`.

No primeiro bloco `application/ld+json`, dentro do objeto `Dentist`, acrescente (ajuste os dias e as horas):

```json
"openingHoursSpecification": [
  {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
    "opens": "08:00",
    "closes": "18:00"
  }
]
```

### Google Maps / avaliações

1. Apague o comentário `GOOGLE` na primeira dobra e coloque o link real no `href` do botão "Ver avaliações no Google".
2. Inclua a mesma URL no array `sameAs` do JSON-LD, ao lado do Instagram.

### Domínio

Se o domínio deixar de ser `vitoriazanoni.com.br`, atualize:

- `CNAME` (só o domínio, sem `https://`)
- `<link rel="canonical">`, `og:url` e as URLs do JSON-LD
- `robots.txt` e `sitemap.xml`

## Publicar no GitHub Pages

No plano gratuito o repositório precisa ser público.

1. Envie estes arquivos para a branch `main`.
2. No repositório: **Settings → Pages → Build and deployment**.
3. **Deploy from a branch**: branch `main`, pasta `/ (root)`, e salve.
4. Em **Custom domain**, confirme `vitoriazanoni.com.br` e salve. O arquivo `CNAME` já está na raiz.
5. Configure o DNS (passo abaixo) antes de marcar **Enforce HTTPS**. O certificado só aparece depois que o domínio aponta para o GitHub.

Há um arquivo `.nojekyll` para o Pages publicar a pasta `assets` sem filtro do Jekyll.

## DNS no Registro.br

Faça esta etapa depois de salvar o domínio nas configurações do GitHub Pages.

1. Entre em [registro.br](https://registro.br), abra `vitoriazanoni.com.br` e vá em **DNS**.
2. Remova registros de estacionamento ou qualquer `A`, `AAAA` ou `CNAME` antigo do domínio e do `www`.
3. Crie quatro registros `A` no domínio raiz (nome em branco ou `@`, como o painel pedir):

   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`

4. Opcional, quatro registros `AAAA` no mesmo nome:

   - `2606:50c0:8000::153`
   - `2606:50c0:8001::153`
   - `2606:50c0:8002::153`
   - `2606:50c0:8003::153`

5. Crie um `CNAME` com nome `www` e valor `SEU-USUARIO.github.io.` (troque `SEU-USUARIO` pelo usuário do GitHub; o ponto final faz parte do registro no Registro.br).
6. Não use registro curinga (`*`).
7. A propagação pode levar até 24 horas. Quando `https://vitoriazanoni.com.br/` abrir, volte em **Settings → Pages** e marque **Enforce HTTPS**.

O endereço canônico é sem `www`. O `www` deve cair no mesmo site.

## Google Search Console

1. Abra o [Google Search Console](https://search.google.com/search-console) e adicione a propriedade `https://vitoriazanoni.com.br/`.
2. Verifique por registro TXT no DNS do Registro.br, ou pelo arquivo HTML que o Google oferece: coloque esse arquivo na raiz do repositório, envie de novo e confirme.
3. Em **Sitemaps**, envie `https://vitoriazanoni.com.br/sitemap.xml`.
4. Use **Inspecionar URL** na página inicial e peça a indexação.

O perfil da empresa no Google (ficha do Maps) é separado deste site. Quando a ficha estiver ativa, use o mesmo nome, o mesmo telefone `(44) 99886-2014` e o mesmo endereço: Av. José Custódio de Oliveira, 1764 - Centro, Campo Mourão - PR.

## Texto e ética

O site fala sempre em **atendimento na Clínica Ideal**. Ela não é apresentada como proprietária da clínica.

Ao editar textos, mantenha o tom informativo do Código de Ética Odontológica do CFO: sem preço, sem promoção e sem promessa de resultado.

## Arquivos

- `index.html` — página
- `styles.css` — estilo
- `404.html` — página inexistente
- `robots.txt` e `sitemap.xml`
- `CNAME` — domínio no GitHub Pages
- `favicon.svg` e `assets/` — ícones, retrato e imagem de compartilhamento
