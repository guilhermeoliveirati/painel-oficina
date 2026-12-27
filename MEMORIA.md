# MEMÓRIA DO PROJETO — Painel da Oficina

> Arquivo para orientar qualquer IA ou pessoa que for mexer neste projeto. Leia inteiro antes de alterar algo.
> Este repositório é **público**: não coloque aqui dados de clientes, chaves, senhas nem e-mails.
> Informações privadas (contas, IDs de projeto) ficam em `../MEMORIA-PRIVADA.md`, fora do repositório.

## Regras obrigatórias

1. **Toda alteração aumenta a versão** — constante `VERSAO` no topo do `<script>` de `painel.html`
   (aparece no rodapé "Criado por Guilherme Oliveira | Versão x.x.x") — e ganha uma linha em **Versões**, no fim deste arquivo.
   - correção pequena: `x.x.+1` (1.4.0 → 1.4.1)
   - recurso novo ou mudança visível: `x.+1.0` (1.4.1 → 1.5.0)
   - mudança que quebra o formato do `dados.json`: `+1.0.0`
2. **Nunca enviar dados para o GitHub**: `dados.json`, `.xlsx` e `.csv` estão no `.gitignore`. Conferir `git status` antes de cada commit.
3. **Nunca gravar chaves no código.** A chave da Gemini fica dentro do `dados.json` (`gemini.chave`).
   As únicas credenciais no código são as públicas do Google (ID do cliente OAuth, chave do Picker e número do projeto), que não dão acesso a dados.
4. Textos da interface em **português do Brasil**. Tamanhos de letra em `rem` (o "Tamanho da letra" muda o `font-size` do `html`); **não usar CSS `zoom`** (quebra os gráficos no Android). Valores em R$ com `brl()`.
5. A venda **nunca é salva sozinha**: voz/Gemini só preenchem o formulário; quem salva é o usuário.
6. Antes de mexer no `dados.json` por fora do painel, fazer cópia de segurança. O painel aberto em outro aparelho recarrega sozinho quando o arquivo muda.

## O que é

Painel em **um único arquivo HTML** (`painel.html`, sem build, sem framework) para o mecânico lançar vendas, despesas e dízimo
e ver histórico e evolução desde nov/2021. Substituiu as planilhas mensais `Mecanica/<ano>/<mês> - Mecanica Vx - <Mês>.xlsx`
(o histórico foi importado delas; as planilhas ficam como arquivo morto).

- Publicado no **GitHub Pages**: `https://guilhermeoliveirati.github.io/painel-oficina/painel.html` (repositório `guilhermeoliveirati/painel-oficina`, branch `main`, pasta raiz). `git push` publica sozinho em ~1 minuto.
- Bibliotecas por CDN: Chart.js 4.4.1 (gráficos) e SheetJS 0.18.5 (gerar Excel). Sem internet, gráficos e Excel não funcionam; o resto sim.

## Arquivos (pasta `Meu Drive/Mecanica/Painel`, que é o repositório git)

| Arquivo | Para quê |
|---|---|
| `painel.html` | todo o painel (HTML + CSS + JS) |
| `dados.json` | **os dados** (fora do git, sincronizado pelo Google Drive) |
| `index.html` | redireciona para `painel.html` |
| `manifest.webmanifest`, `icone*.png/svg` | app instalável ("Adicionar à tela inicial") |
| `LEIA-ME.md` | instruções curtas de uso e configuração do Google |
| `MEMORIA.md` | este arquivo |

## Onde os dados ficam e como são abertos

O painel tem duas "fontes" com a mesma interface (`ler()`, `versao()`, `gravar(json)`):

- **local** — Chrome/Edge no computador, File System Access API sobre o `dados.json` da pasta do Google Drive.
  O identificador do arquivo fica no IndexedDB (`painel-oficina` › `kv` › `handle`). Confere mudanças a cada 5 s.
- **drive** — qualquer navegador (tablet). Login Google Identity Services (token, escopo `drive.file`) + Google Picker para escolher o arquivo uma vez;
  lê/grava pela Drive API v3 (`files/{id}?alt=media` e `upload ... uploadType=media`). Token dura ~1 h (botão "Entrar no Google de novo"). Confere a cada 15 s.
  Guardado no `localStorage`: `modo`, `driveArquivo`, `gToken`, `gJaAutorizou`, `gEmail` (conta usada, vira `hint` no login para não pedir a conta de novo), `jaAbriu`, `zoom`.

### Salva no aparelho primeiro, envia depois (desde 1.10.0)

- `salvar()` grava na hora a **cópia deste aparelho** (IndexedDB `painel-oficina` › `kv` › `copia`) e agenda `sincronizar()`. Sem login ou sem internet nada se perde: a faixa amarela (`#aviso`) mostra quantas alterações faltam enviar.
- Ao abrir a página, a cópia aparece direto, **sem esperar login**; a tela "Abrir os dados" só aparece na primeira vez ou em Config › "Trocar o arquivo de dados…".
- `copia` = `{dados, base, versao, arq, rev, quando}`. `base` é o arquivo como estava na última sincronização; a diferença entre `base` e `dados` é o que falta enviar (`faltaEnviar()`).
- **Nunca grava por cima:** se a versão do arquivo mudou (`lastModified` ou `version` do Drive), lê e **junta** (`juntar(base, minha, outra)`), lançamento por lançamento. Os dois lados mudaram o mesmo lançamento: vale este aparelho e aparece um aviso. Um apagou e o outro editou: fica o editado.
- Duas abas abertas: cada gravação junta o que a outra fez (`absorver`, contador `rev`, `BroadcastChannel`) e só uma sincroniza por vez (`navigator.locks`).
- Campo novo no `dados.json`: listas com `id` entram em `LISTAS` e objetos por chave em `MAPAS`; o resto é comparado inteiro.
- A cópia contém tudo do `dados.json` (inclusive a chave da Gemini). "Limpar dados do site" no navegador apaga a cópia: só fazer isso sem nada para enviar.

## Formato do `dados.json`

```jsonc
{
  "versao": 1,                       // formato do arquivo (não é a versão do painel)
  "atualizado": "2026-11-02T10:00:00",
  "proximoId": 1352,                 // legado (até 1.9.7: ids "v123", "d123"); desde 1.10.0 o id é "v"/"d" + hora + aleatório, para dois aparelhos sem internet não repetirem
  "taxas": { "Dinheiro": 0, "Pix": 0, "Débito": 0.0137, "Crédito 1x": 0.0315, "...": 0, "Crédito 10x": 0.1106 },
  "margemPadrao": 10,                // opcional; % de margem em peças sugerida (padrão 10)
  "vendas": [ { "id", "data": "AAAA-MM-DD", "cliente", "pecas", "descPecas", "servico", "cobrado", "metodo", "taxa", "lucro", "obs" } ],
  "despesas": [ { "id", "data", "categoria", "descricao", "valor" } ],
  "pendencias": [ ... ],            // legado: a aba Pendências foi removida na 1.6.0; o painel não lê nem grava mais
  "dizimos": { "AAAA-MM": { "itens": [ { "nome", "valor" } | { "nome", "auto": true } ], "dado": 915.11 } },   // "dado" só existe se foi marcado como entregue
  "contatos": { "ze da silva": "11987654321" },   // opcional; nome normalizado (norm) → DDD + número
  "gemini": { "chave": "…", "modelo": "gemini-x.y-flash" }   // opcional
}
```

## Regras de negócio (combinadas com o dono)

- **Venda de peças** = preço original de loja que o cliente paga. **Desconto/margem em peças** (`descPecas`) = o que o mecânico ganhou comprando mais barato; padrão 10% das peças, editável. É **lucro**, não desconto ao cliente.
- **Valor cobrado** = peças + serviço + um valor a mais que o mecânico decide na hora (pode ser menor, se der desconto).
- **Taxa** = `cobrado × taxa do método` (tabela em Config).
- **Lucro da venda = cobrado + descPecas − pecas − taxa** (= serviço + margem + cobrado a mais − taxa). Explicado no botão "i" da tela de venda.
  Planilhas de mar–set/2026 usavam fórmula errada (ignoravam o cobrado a mais); foram corrigidas. Lucros de fev e abr/2022 foram digitados à mão e **não** devem ser recalculados.
- **Despesa vale para o mês inteiro** (desde 1.12.0): a tela pede só mês/ano e grava `data` com dia 1 (`AAAA-MM-01`); despesas antigas podem ter outro dia, que não é mostrado.
- **Lucro final do mês** = soma dos lucros − despesas. Despesas por mês só existem de mar/2026 em diante.
- **Dízimo** (desde 1.11.0): entradas do mês (até 4: Oficina, Aluguel, outras) − despesas do mês = base; **dízimo = 10% da base** (0 se a base for negativa). Tudo passa por `contaDizimo(mes)`. Item "Oficina" com `auto: true` = lucro das vendas, **sem** descontar despesas (elas são descontadas uma vez só, no total). Mês sem registro = automático: Oficina + Aluguel do último mês lançado (`aluguelAnterior`), só gravado quando algo é alterado. Excluir grava `itens: []`. "Copiar valores do mês anterior" copia só os itens não automáticos.
- **Fica para você** (Fechamento) = entradas (Oficina + Aluguel + outras) − despesas − dízimo. Até a 1.12.0 o Resumo não somava o aluguel.
- **Dízimo dado**: grava em `dado` o valor entregue; se a conta mudar depois, a tela mostra a diferença e o "fica" usa o valor dado.
- Nomes de clientes: primeira letra de cada palavra maiúscula (`nomeProprio`), exceto "da, de, do, das, dos, e".

## Layout (desde 1.13.0)

- Aprovado por imagens "hoje × proposta" em 2026-12-27. Menu com 5 telas (`#nav`): em cima no computador, embaixo no tablet/celular (até 900 px). Config é o botão no topo (`#btnCfg`).
- **Um mês só para todas as telas**: variável `MES`, trocada por `setMes()` no topo. Trocar de tela: `irPara(aba, mes?)`.
- **Tudo em `rem`, inclusive larguras mínimas** (`auto-fit`/`minmax`): com px fixo, na letra "Maior" os botões Salvar/Limpar empilhavam e o mês ficava cortado. Ao mexer no visual, testar letra Normal, Maior e Muito grande em 360, 601 (Tab A7 Lite em pé, o aparelho da oficina), 800 e 1280 px.
- Botões lado a lado ficam em `.botoes`. Itens de lista são `<details>`: tocar mostra Editar/Apagar. Vendas usa tabela no computador (`#tVendasBox`) e lista por dia no tablet (`#vCards`).
- `toast(texto, desfazer?)`: aviso rápido embaixo; apagar e lançar despesa fixa têm "Desfazer".
- **Voltar ao layout anterior:** `Mecanica/Backup painel/painel-1.12.0.html` (ou o commit da v1.12.0). Ao voltar, aumentar a versão normalmente.

## Telas

- **Início** (`geral`): mês atual, aviso de despesas fixas faltando, atalhos, faturamento por mês, últimas vendas e "Análise do ano" (gráficos e tabelas, desenhados só quando aberta: `renderAnalise`).
- **Vendas**: formulário com lucro sempre à vista, voz/Gemini, lista do mês, Excel do mês.
- **Despesas**: fixas (`fixasDe(mês)`: MEI e Combustível; o INSS só até out/2026, a pedido) com lançamento em um toque pelo último valor, outras, total por mês.
- **Fechamento**: junta os antigos Dízimo e Resumo. Conta do mês, dízimo (com "Marcar como dado") e o que fica.
- **Clientes**: busca/histórico, "vale chamar de volta" com WhatsApp, melhores clientes. · **Config**.

## Venda por voz (Gemini)

- Fala → texto: Web Speech API do navegador (`pt-BR`). O Chrome encerra o reconhecimento nas pausas; o painel religa até o usuário tocar em "Parar" (máx. 2 min).
- Texto → campos: Gemini API (`generativelanguage.googleapis.com/v1beta`, cabeçalho `x-goog-api-key`), saída JSON com `responseSchema`,
  `temperature: 0` e `thinkingConfig.thinkingBudget: 0` (muito mais rápido). O prompt leva a data de hoje, os métodos de pagamento e os nomes de clientes já cadastrados.
- Modelos: lista os "Flash" da chave (último que funcionou, depois numerados do mais novo, depois preview, depois lite), tenta até 6 com limite de 10 s cada e passa ao próximo se der 503/429/demora; se todos falharem, espera (usa o `retryDelay` do erro) e faz mais uma rodada. Guarda o que funcionou em `gemini.modelo`.
- Plano gratuito tem **limite por minuto**: não disparar vários testes em paralelo com a chave real (foi o que causou o 429 em 2026-11-02).

## Como testar sem mexer nos dados reais

Copiar `painel.html` + `dados.json` para uma pasta temporária, servir com `python -m http.server 8765` e, no console da página:
`D = await fetch('dados.json').then(r=>r.json()); iniciar();` — sem "fonte", nada é gravado.
Para testar a sincronização, usar dados inventados e trocar o `fetch` da página por um Google Drive de mentira (testar: sem login, sem internet, outro aparelho alterando, duas abas).
`http://localhost:8765` está autorizado no cliente OAuth para testes. Conferir sintaxe extraindo o último `<script>` e rodando `node --check`.

## Versões

| Versão | Data | Mudança |
|---|---|---|
| 1.0.0 | 2026-10-29 | Painel inicial: vendas, despesas, clientes, pendências, gráficos; histórico importado das planilhas 2021–2026 |
| 1.1.0 | 2026-10-30 | Dízimo, Resumo, Excel do mês, margem editável, "cobrado a mais", nova fórmula de lucro, botão "i" |
| 1.2.0 | 2026-10-31 | Web app: abre o dados.json pelo Google Drive (tablet), GitHub Pages, ícone e manifest |
| 1.3.0 | 2026-10-31 | Tamanho da letra por aparelho; orientação de escolha do arquivo só na primeira vez |
| 1.4.0 | 2026-11-02 | Venda por voz com Gemini (troca de modelo, nomes compostos, microfone contínuo); rodapé com autor e versão |
| 1.5.0 | 2026-11-02 | Vendas: campo Obs removido do formulário e da lista (obs antigas continuam no arquivo, no histórico do cliente e no Excel); Gemini não preenche mais obs |
| 1.5.1 | 2026-11-02 | Gemini: diferencia limite do plano gratuito (429) de sobrecarga (503), usa também modelos preview/lite, espera e tenta de novo antes de desistir |
| 1.5.2 | 2026-11-02 | Gemini: modelo desativado pelo Google (404) sai da lista na hora |
| 1.5.3 | 2026-11-02 | Campos numéricos: o 0 some ao tocar no campo e volta se sair sem digitar |
| 1.6.0 | 2026-11-02 | Login Google lembra a conta usada (não pede para escolher de novo); aba Pendências removida |
| 1.7.0 | 2026-11-02 | Status discreto no topo ("☁ Drive"); botão "Exportar" à direita na linha do Mês/Buscar; texto de preenchimento automático movido para o "i" |
| 1.7.1 | 2026-11-02 | Tamanho da letra sem CSS zoom (letras em rem): no tablet o zoom fazia os gráficos crescerem e a tela ficava desalinhada |
| 1.7.2 | 2026-11-02 | Topo compacto em telas estreitas: título e status na mesma linha, menu numa linha só com rolagem lateral |
| 1.7.3 | 2026-11-02 | Título "Painel da Oficina" removido do topo; topo fino em uma linha (menu com rolagem lateral + status) |
| 1.8.0 | 2026-11-02 | Dízimo: botão "Copiar valores do mês anterior" (só os valores fora da Oficina, que continua automática); lançado Aluguel R$ 1.764 de jul a nov/2026 |
| 1.8.1 | 2026-11-02 | Topo no tablet em duas linhas de 4 casas (botões maiores, afastados do topo; status na última casa) |
| 1.8.2 | 2026-11-02 | Dízimo: tabela do mês cabe na largura do tablet |
| 1.9.0 | 2026-11-02 | Novo layout (aprovado por imagens antes × depois): menu embaixo com ícones no tablet, cartões com sombra, campos maiores, KPIs coloridos, pagamento em botões, vendas do mês em cartões no tablet, ícones nos títulos. Backup do antigo: tag `v1.8.2-layout-antigo` |
| 1.9.1 | 2026-11-04 | Correção: escolher as parcelas do crédito (2x–10x) voltava para 1x. Testar seletores com os eventos `input` **e** `change`, nessa ordem |
| 1.9.2 | 2026-11-04 | Rodapé (criador e versão) aparecia escondido atrás do menu de baixo no tablet |
| 1.9.3 | 2026-11-05 | Cartões das vendas do mês mostram a taxa do cartão (em vermelho) quando houver |
| 1.9.4 | 2026-11-05 | Vendas do mês: Mês, Buscar e Exportar sempre na mesma linha |
| 1.9.5 | 2026-11-05 | Vendas: no lugar da conta do lucro fica só "ⓘ Como o lucro é calculado"; ao tocar abre a explicação, com a conta da venda atual no topo |
| 1.9.6 | 2026-11-05 | Vendas: mais espaço entre pagamento, "Como o lucro é calculado" e Salvar/Limpar |
| 1.9.7 | 2026-11-05 | "🎤 Falar venda" discreto ao lado do título; o campo de texto e o Preencher só aparecem depois de tocar nele e somem ao salvar ou limpar |
| 1.10.0 | 2026-12-16 | Salva primeiro no aparelho e envia ao Google Drive depois: abre e lança sem login ou sem internet, mostra quantas alterações faltam enviar e junta com o que foi feito em outro aparelho em vez de pedir para refazer. Config: "Trocar o arquivo de dados…". Backup do anterior: `Mecanica/Backup painel/painel-1.9.7.html` |
| 1.11.0 | 2026-12-27 | Dízimo: mostra as entradas (Oficina + Aluguel), desconta as despesas do mês, calcula os 10% e mostra a sobra; Aluguel já vem preenchido com o do último mês e pode ser alterado; histórico e Excel no mesmo formato. Dízimo dos meses anteriores não mudou |
| 1.11.1 | 2026-12-27 | Dízimo: sai a linha/coluna "Sobra" (o lucro líquido fica só no Resumo); "Dízimo a dar (10%)" em destaque no fim e logo depois do mês no histórico |
| 1.12.0 | 2026-12-27 | Despesas: só mês e ano no lançamento, na lista, no Excel e no CSV; depois de salvar, o formulário continua no mesmo mês |
| 1.13.0 | 2026-12-27 | Novo visual em todas as telas e menu de 5 itens; mês único no topo; aviso e lançamento rápido de MEI/INSS/combustível; Fechamento junta Dízimo e Resumo, soma o aluguel e marca o dízimo como dado; telefones e WhatsApp em Clientes; Desfazer ao apagar; corrige botões empilhados e mês cortado com letra Maior |
| 1.13.1 | 2026-12-27 | A partir de novembro/2026 o INSS deixa de ser despesa fixa: sai do aviso e da lista de todo mês e continua como categoria em Nova despesa; logo nova (carro). Ao trocar a logo de novo, aumentar o `?v=` dos ícones no manifest e no painel.html |
