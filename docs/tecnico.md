# Notas técnicas

Instruções de preenchimento, publicação e manutenção do site da Dra. Vitória Zanoni. A descrição pública do site está no [README](../README.md).

## Ver no computador

Na pasta do projeto:

```bash
python3 -m http.server 8741
```

Abra `http://127.0.0.1:8741`.

## O que ainda precisa ser preenchido

Estes pontos não estão marcados no `index.html`. Use esta tabela para localizar cada um.

| O quê | Onde | O que fazer |
| --- | --- | --- |
| Foto | `assets/dra-vitoria.webp`, no retrato da primeira dobra | Trocar o arquivo, não o texto alternativo |
| E-mail | rodapé, dentro de `.footer-id`, depois do CEP | Incluir o e-mail quando existir |
| Horários | `#horarios`, na seção Localização, e o JSON-LD do nó `Dentist` | Colocar só o horário em que ela atende |
| Google | botões da primeira dobra (`.actions`) e os arrays `sameAs` | Colar o link do perfil certo |
| Formação | seção Sobre e o nó `Person` do JSON-LD | Manter graduação, pós e cursos iguais nos dois lugares |
| FAQ | `mainEntity` do JSON-LD | Manter igual às perguntas da página |
| Domínio | canônico, Open Graph, JSON-LD, `sitemap.xml`, `robots.txt` e `CNAME` | Já está `vitoriazanoni.com.br` |

O horário público da Clínica Ideal não foi usado de propósito. Ela atende em sala no local e o horário dela pode ser outro. Enquanto isso, a página diz que o atendimento é com hora marcada.

O botão de avaliações do Google fica oculto até existir o link certo. Não aponte esse botão para o perfil de outra pessoa ou para a ficha da clínica se as avaliações não forem dela.

### Foto

Substitua `assets/dra-vitoria.webp` por uma foto quadrada, no mínimo 800×800, de preferência até 150 KB. O site corta a imagem em círculo: deixe o rosto no centro. Uma forma simples de gerar o WebP é o [Squoosh](https://squoosh.app/).

O texto alternativo já descreve a Dra. Vitória. Só altere se a imagem deixar de ser o retrato dela.

A imagem de compartilhamento (WhatsApp e Instagram) é `assets/og-cover.jpg`, em 1200×630. Troque o arquivo se quiser a foto nesse cartão e mantenha o mesmo nome.

Enquanto a foto não entra, o site mostra o monograma VZ em rosa-framboesa (`#B04476`), a mesma cor do botão principal de agendamento.

### E-mail

No rodapé, dentro de `.footer-id`, depois do parágrafo do CEP, acrescente por exemplo:

```html
<a href="mailto:contato@vitoriazanoni.com.br">contato@vitoriazanoni.com.br</a>
```

No JSON-LD, dentro do nó `Dentist`, pode entrar também `"email": "contato@vitoriazanoni.com.br"`.

### Horários

Troque o parágrafo `#horarios`. Exemplo de texto visível: `Segunda a sexta, das 08h às 18h`.

No bloco `application/ld+json`, dentro do nó `Dentist` do `@graph`, acrescente (ajuste os dias e as horas):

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

### Formação

A lista visível está na seção Sobre, no título "Formação". Ao alterar graduação, universidade, ano, pós-graduações ou cursos, repita os mesmos dados no nó `Person` do JSON-LD:

```json
"alumniOf": {
  "@type": "CollegeOrUniversity",
  "name": "Nome da universidade"
},
```

E acrescente um item em `hasCredential` para cada pós-graduação:

```json
{
  "@type": "EducationalOccupationalCredential",
  "name": "Pós-graduação em ...",
  "credentialCategory": "Pós-graduação",
  "recognizedBy": { "@type": "CollegeOrUniversity", "name": "Instituição" }
}
```

Só use "especialista" ou "ortodontista" no site se a especialidade estiver registrada no CRO-PR. Sem esse registro, o texto continua falando em "ortodontia" e "atendimento em ...".

### Perguntas frequentes

As perguntas da seção "Perguntas frequentes" estão repetidas no JSON-LD, em `mainEntity` do nó `WebPage`/`FAQPage`. Ao editar, adicionar ou remover uma pergunta, faça o mesmo nos dois lugares, com o texto idêntico. Os textos de tratamentos e dúvidas são informativos e devem ser revisados pela Dra. Vitória antes da publicação.

### Google Maps / avaliações

1. Na primeira dobra, dentro de `.actions`, depois do link "Como chegar" e antes do Instagram, acrescente o botão com o link real do perfil:

```html
<a class="btn btn-ghost" href="LINK_DO_PERFIL" target="_blank" rel="noopener noreferrer">
  <svg viewBox="0 0 24 24" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="m12 3.2 2.2 4.6 5 .7-3.6 3.5.9 5.1L12 14.8 7.5 17.1l.9-5.1L4.8 8.5l5-.7L12 3.2z"/></svg>
  <span>Ver avaliações no Google</span>
</a>
```

2. Inclua a mesma URL nos dois arrays `sameAs` do JSON-LD (nós `Dentist` e `Person`), ao lado do Instagram.

### Domínio

Canônico, Open Graph, JSON-LD, `sitemap.xml`, `robots.txt` e o arquivo `CNAME` usam `https://vitoriazanoni.com.br/`. Se o domínio mudar, atualize os seis:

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

Depois de publicado, teste a página no [Rich Results Test](https://search.google.com/test/rich-results) e no [Schema Markup Validator](https://validator.schema.org/).

## SEO fora do site

Para buscas como "dentista em Campo Mourão", o Google mostra primeiro o mapa com três resultados. Quem aparece ali depende mais da ficha no Google do que do site. Em ordem de impacto:

1. **Perfil da Empresa no Google**: crie a ficha como profissional individual (ela atende dentro da Clínica Ideal). Nome: `Dra. Vitória Zanoni`, sem palavras-chave extras. Categoria principal `Dentista`; cadastre cada tratamento em Serviços; site `https://vitoriazanoni.com.br/`; telefone e endereço idênticos aos do site. Adicione fotos reais do consultório e da Dra. Vitória.
2. **Avaliações**: depois de cada atendimento, envie pelo WhatsApp o link curto de avaliação da ficha. Responda todas, inclusive as negativas, sem expor dados de saúde do paciente.
3. **Mesmos dados em todo lugar**: nome, endereço e telefone escritos do mesmo jeito em Doctoralia, Bing Places, Apple Business Connect (Apple Maps), Facebook e no site da Clínica Ideal.
4. **Links**: peça à Clínica Ideal um link para este site. Coloque o site na bio do Instagram no lugar de agregadores de links.
5. **Fotos**: troque o retrato provisório pela foto profissional (veja a seção Foto) e use fotos do consultório na ficha do Google. Antes e depois de pacientes seguem as regras do CFO.
6. **Medição**: acompanhe impressões, cliques e posições no Search Console e as ligações, rotas e cliques no site no painel da ficha do Google. Se instalar Google Analytics, inclua aviso de cookies por causa da LGPD.

## Texto e ética

O site fala sempre em **atendimento na Clínica Ideal**. Ela não é apresentada como proprietária da clínica.

Ao editar textos, mantenha o tom informativo do Código de Ética Odontológica do CFO: sem preço, sem promoção e sem promessa de resultado.

## Arquivos

- `index.html` — página
- `styles.css` — estilo. Ao alterar este arquivo, aumente o número em `styles.css?v=` no `index.html` e no `404.html`, para o navegador não usar a versão antiga em cache
- `404.html` — página inexistente
- `robots.txt` e `sitemap.xml`
- `CNAME` — domínio no GitHub Pages
- `favicon.svg` e `assets/` — ícones, retrato e imagem de compartilhamento
- `assets/fonts/` — fontes Cormorant Garamond e Outfit (licença OFL), hospedadas no próprio site
