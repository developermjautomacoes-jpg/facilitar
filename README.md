# Sistema de gestão — Facilitar Serviços Contábeis

Memorandos de entrada de empresa, painel gerencial da carteira, colaboradores, certificados digitais, captura de NFS-e e planejamento tributário.
Front-end em **React + Vite + TypeScript + CSS Modules** (`frontend/`), back-end em **PHP** (`api.php`, arquivos JSON no volume `/data`).

Produzido por **NEEKO Automação Inteligente**.

## Estrutura

```
api.php                      back-end (ações via ?acao=..., senha no cabeçalho X-Senha)
nfse.php                     captura de NFS-e no ADN, incluído pelo api.php nas ações nfse*
legado/index.html            formulário do memorando (CNPJ/IE, CNAEs, sócios, prévia A4, PDF e Word), aberto pelo front-end em modo embutido
planejamento/                simulador de planejamento tributário (fora da pasta pública; entregue pelo api.php)
frontend/
  public/logo-facilitar.png  logo do menu lateral e do login
  scripts/gerar-anexos-cnae.mjs  gera src/lib/cnaeAnexos.json a partir da tabela CNAE do legado
  src/
    App.tsx                  rotas (HashRouter: funciona na raiz e em /memorandos sem regra no Apache)
    styles/tokens.css        TODAS as cores, fontes, espaçamentos, bordas e sombras globais
    styles/global.css        reset e base
    styles/janelas.css       tema das janelas embutidas (memorando e planejamento), compilado como assets/janelas.css
    types/                   tipos compartilhados (memorando, colaborador, certificado, planejamento, auth)
    lib/                     formatadores e regras puras (format, memorando, storage, constantes, files)
    services/                camada de acesso ao api.php (http + um serviço por domínio)
    components/ui/           componentes reutilizáveis (Button, Card, Field, Badge, KpiCard, DataTable, Modal, ConfirmDialog, Toast, BarList, PageHeader, Notice, Loading, Icon, EmptyState, Avatar, ImageCropper, NumberInput)
    components/layout/       AppLayout, Sidebar (logo Facilitar), Header (perfil do usuário), Footer (NEEKO), navegação
    features/                um módulo de negócio por pasta
      auth/                  login e contexto de autenticação
      painel/                painel gerencial (indicadores, gráficos, resumo mensal)
      memorandos/            arquivo, ações de situação e editor (módulo legado embutido)
      colaboradores/         cadastro e empresas vinculadas
      configuracoes/         certificados digitais
      nfse/                  captura em lote de NFS-e, notas por competência, Excel e XML
      planejamento/          planejamento tributário salvo no servidor
      precificacao/          preço de venda (produto e serviço) com CBS/IBS e transição 2026-2035
      perfil/                perfil do usuário (nome, cargo, contato e foto com zoom e enquadramento)
```

### Regras de arquitetura
1. Cada módulo de negócio fica em `src/features/<modulo>/`, com suas telas, componentes próprios e CSS Modules.
2. Antes de criar um componente, verifique `src/components/ui/` e `src/components/layout/`.
3. Cores, fontes, espaçamentos, bordas e sombras só em `src/styles/tokens.css`; os componentes usam as variáveis.
4. Tipos compartilhados em `src/types/`; formatadores e funções auxiliares em `src/lib/` (sem duplicar).
5. Chamadas ao back-end só pela camada `src/services/` — telas e componentes visuais não chamam `fetch`.

## Integração com o back-end (api.php)

Autenticação: senha única da equipe (`SENHA_ACESSO`) enviada no cabeçalho `X-Senha`, com o nome do usuário gravado no histórico. O login valida a senha com a ação `listar`. A credencial fica no navegador com a mesma chave do módulo legado (`memo-cred`), para os dois funcionarem juntos. Se o servidor responder 401, o sistema volta para o login.

| Serviço (`frontend/src/services`) | Ações do api.php | Usado em |
|---|---|---|
| `authService` | `listar` (validação da senha) | Login |
| `memorandosService` | `listar`, `status`, `cliente`, `excluir` | Painel, Arquivo, Colaboradores |
| `colaboradoresService` | `colabs`, `colabsalvar`, `colabexcluir` | Colaboradores, Painel |
| `certificadosService` | `certlistar`, `certenviar`, `certpadrao`, `certremover` | Configurações |
| `planejamentoService` | `planejamento`, `planlistar`, `planler`, `plansalvar`, `planexcluir` | Planejamento tributário |
| `perfilService` | `perfil`, `perfilsalvar` | Meu perfil, cabeçalho |
| `nfseService` | `nfseempresas`, `nfseempresasalvar`, `nfseempresaexcluir`, `nfsecapturar`, `nfsenotas`, `nfseverificar`, `nfseacesso`, `nfseprocurador`, `nfseprocuradorsalvar`, `nfsediagnostico`, `nfsereiniciar`, `nfsexmls`, `nfsezip` | Captura de NFS-e |
| módulo legado (`legado/index.html`) | `salvar`, `cnpj`, `ie`, `colabs`, `certlistar`, `listar` | Novo / editar / visualizar memorando, PDF e Word |

Endpoints novos: `perfil` (GET `?usuario=`) e `perfilsalvar` (POST `{usuario, nomeExibicao, cargo, email, telefone, foto}`), autenticados por `X-Senha`. O perfil fica em `DADOS_DIR/perfis/<usuario>.json`; a foto é recortada no navegador (JPEG 320×320, até ~300 KB) e gravada como data URL. Não há outros endpoints novos.

### Importação de memorandos antigos
`lib/importarMemorando.ts` aceita dois modelos de .docx: o que abre com "Em 10 de março de 2025" e "Aos setores de ...", e o de rótulos numerados, que abre com "Data:29/08/2025" e termina em "CONSIDERAÇÕES GERAIS". CNAE com número de dígitos errado não é adivinhado: gera aviso e vai para as observações.

### Importação do Acessórias
`lib/importarAcessorias.ts` lê o relatório de empresas (.csv com ";") pelo nome das colunas. Regime, pró-labore e folha saem da coluna Regime; os responsáveis vão para os departamentos; o que não tem campo próprio vai para as observações. Como o relatório vem sem "Cli. desde", "Cliente desde" usa a data de Cadastro. 

Nas duas origens, a tela de revisão mostra as empresas antes de gravar, com código do memorando (em branco = automático) e data de entrada editáveis. Empresa já cadastrada ou repetida no arquivo não é importada, e a ação `salvar` confere o CNPJ de novo no servidor (`semDuplicar`). Memorando cancelado não conta como cadastrado.

### Atualização em lote pelo CNPJ
No Arquivo, os memorandos marcados são consultados um a um (`lib/atualizarMemorando.ts`, mesma regra do quadro do formulário). A tela mostra as diferenças, e só o que continuar marcado é gravado pela ação `salvar`, com registro no histórico.

### Planejamento tributário: receitas segregadas por atividade
Cada empresa do cenário pode separar a receita por atividade ("+ Segregar receitas por atividade"), por exemplo 70% serviço contábil e 30% consultoria, ou serviço com revenda de mercadorias. Cada atividade tem segmento, parte da receita, Anexo (Simples), alíquota de ISS (Presumido/Real) e redução de CBS/IBS próprios.
- Simples: alíquota efetiva de cada Anexo com o RBT12 da empresa inteira e fator r da empresa (Res. CGSN 140/2018, arts. 21, 25 e 26); ISS fixo só na atividade contábil; Anexo IV junto com outros Anexos leva CPP/RAT fora do DAS na proporção da receita do Anexo IV (premissa indicada no relatório).
- Presumido: presunção de cada atividade (Lei 9.249/1995, art. 15, § 2º).
- CBS/IBS: base e redução de cada atividade (LC 214/2025, arts. 12, V, e 126 a 133), crédito das compras uma vez só na empresa; alerta do art. 127, § 1º, II quando a redução de 30% convive com outra atividade.
- Desoneração da folha: CPRB só sobre a receita das atividades marcadas e CPP integral na proporção das demais (Lei 12.546/2011, art. 9º, § 1º, e art. 9º-A).
Empresas sem segregação calculam exatamente como antes. Novos segmentos: TI/software, engenharia/arquitetura, advocacia, saúde e educação.
- Locação: segmentos "Locação de bens móveis" e "Locação / sublocação de imóveis de terceiros", sem ICMS/ISS (no Simples, Anexo III sem a parcela de ISS) e, nos imóveis, CBS/IBS com redução de 70% (LC 214, art. 261, parágrafo único).
- Aluguel pago a terceiros: campo próprio nas Informações padrão; a parte paga a locador contribuinte gera crédito de CBS/IBS à alíquota reduzida em 70% (regime regular e Simples híbrido) e entra nas despesas.

### Planejamento tributário: início de atividade e DAS da competência
- "Início de atividade": mês de abertura, mês em que toda a receita informada é faturada e receita anterior. O período passa a ser o ano do faturamento.
- Regras de 2027 (Res. CGSN 190/2026): 1º e 2º meses na 1ª faixa com fator r de 0,28; do 3º ao 13º mês, RBT12 proporcional; no mês em que passa o sublimite, ISS/ICMS/IBS seguem no DAS; avisos de sublimite, limite e de reconhecimento da receita.
- Tabelas do Simples de 2027 e 2028 com CBS e IBS na partilha (LC 214/2025, Anexos XVIII a XXII) e ISS efetivo limitado a 5% com redistribuição aos demais tributos.
- Quadro "DAS da competência" com o valor do DAS e a partilha por tributo de cada empresa do Simples (tela e PDF).
- No Presumido, faturamento concentrado em um trimestre usa o limite de R$ 60 mil do adicional do IRPJ.

### Precificação
`#/precificacao` (também pelo botão no Planejamento) calcula o preço de venda pelo método do divisor para Simples puro, Simples híbrido, Lucro Presumido e Lucro Real, no ano escolhido (2026 a 2035). A regra é toda no navegador (`features/precificacao/precificacaoCalc.ts`), com as alíquotas da transição em `src/lib/reforma.ts`: CBS de referência 11,3% (TCU, 28/10/2026), cobrada com −0,1 ponto em 2027-2028 (art. 347), IBS 0,1% de teste e proporcional de 2029 a 2032, ICMS/ISS a 90/80/70/60% de 2029 a 2032 e extintos em 2033, PIS/COFINS só em 2026. CBS/IBS por fora, sobre o preço sem ICMS/ISS (LC 214, art. 12, V). A base legal aparece no rodapé da tela.

O formulário do memorando O formulário do memorando continua no módulo legado (aberto em `#/memorandos/novo` e `#/memorandos/<id>/<editar|ver|pdf|docx>`): ele avisa o front-end ao salvar (`postMessage` "memo-salvo") e o arquivo é recarregado.

### Captura de NFS-e
`#/nfse` baixa as notas pelo ADN (`GET /contribuintes/DFe/{NSU}?cnpjConsulta=...&lote=true`, mTLS com o e-CNPJ). Cada empresa é consultada pelo próprio certificado (mesma raiz do CNPJ) ou por procuração: nesse caso a conexão usa o certificado do procurador, cadastrado na própria tela, e o cliente precisa ter dado a procuração eletrônica da NFS-e a ele no Portal de Serviços da Receita Federal.
- Cada `nfsecapturar` busca um lote (até 50 documentos); a tela repete com pausa. Notas e último NSU são gravados na mesma transação, então a captura retoma do ponto em que parou e não duplica (chave de acesso única).
- HTTP 404 e 400 trazem o motivo no corpo: quem decide é `StatusProcessamento`. HTTP 429 e 5xx geram pausa por empresa (`Retry-After` ou espera crescente).
- A situação da nota sai dos eventos (cancelamento, substituição, análise fiscal, ofício). "Verificar cancelamentos" consulta os eventos de cada nota pela chave.
- A cadeia ICP-Brasil que faltar no .pfx é completada pelo endereço AIA do certificado.
- O Excel tem uma aba por tipo de nota, com linha de total; canceladas e substituídas ficam em aba própria, fora do resumo.
- O DANFSe sai em PDF no navegador (`features/nfse/nfseDanfse.ts`), a partir do XML, conforme a NT SE/CGNFS-e 008/2026, porque a API oficial foi suspensa em 03/08/2026.
- Excel, XML e DANFSe valem para as notas marcadas ou, sem marcação, para toda a competência.
- Captura automática: `nfse-agendador.php` roda no contêiner, confere a agenda a cada minuto e usa a mesma ação `nfsecapturar`. Horário padrão 02:00 (Brasília), ajustável na tela. Só em produção, com janela de 6 horas. Precisa do Docker; na hospedagem compartilhada, só a busca manual.
- Dados em `/data/nfse`: `nfse.sqlite` e os XML por ambiente, CNPJ e competência. Faça backup do volume. Produção e produção restrita ficam separadas.
- Para testes locais: `NFSE_ADN_URL` troca o endereço do ADN e `NFSE_ADN_CA` indica a CA do servidor de teste. Não use em produção.

## Desenvolvimento

```bash
cd frontend
npm install
# em outro terminal, um PHP local servindo a raiz do repositório (o Vite encaminha /api.php e /legado):
#   SENHA_ACESSO=teste DADOS_DIR=/tmp/dados php -S 127.0.0.1:8099 -t ..
npm run dev
npm run build      # compilação de produção (tsc + vite) em frontend/dist
```

Se a tabela CNAE do legado mudar, rode `node scripts/gerar-anexos-cnae.mjs` (anexos do Simples usados no painel).

## Instalação no Easypanel (VPS Hostinger)
1. No Easypanel, crie um serviço **App** e escolha como fonte o GitHub: repositório `developermjautomacoes-jpg/facilitar`, branch `main`.
2. Em **Build**, selecione **Dockerfile** (arquivo `Dockerfile`).
3. Em **Environment**, adicione `SENHA_ACESSO=sua-senha`.
4. Em **Mounts**, crie um **Volume** chamado `dados` com caminho `/data`. É onde ficam os memorandos; sem ele, os dados se perdem a cada atualização.
5. Em **Domains**, aponte o domínio para a porta `80`. O sistema responde tanto na raiz quanto em `/memorandos`.
6. Clique em **Deploy**. Ative o **Auto Deploy** para publicar a cada push.

### Consulta da inscrição estadual (SEFAZ)
A IE é consultada no webservice oficial de cadastro (CadConsultaCadastro4, SVRS) com um certificado A1.
Importe os certificados na aba **Configurações** do sistema (arquivo .pfx/.p12 + senha). Dá para ter vários: escolha o padrão e, em cada consulta, qual usar.
Os arquivos ficam em `/data/cert` (volume) e as senhas ficam cifradas com uma chave derivada de `SENHA_ACESSO` — se essa senha mudar, importe os certificados de novo.

Se a SEFAZ responder "Rejeição 257 – solicitante não habilitado", use um e-CNPJ de empresa habilitada como emissora de NF-e no ES.

## Instalação em hospedagem compartilhada
1. Rode `npm run build` em `frontend/` e envie para a pasta do site o conteúdo de `frontend/dist/`, mais `api.php`, `nfse.php`, `.htaccess`, `config.exemplo.php` e as pastas `legado/` e `planejamento/`.
2. No servidor, copie `config.exemplo.php` para `config.php` e defina `SENHA_ACESSO`.
3. Acesse o endereço da pasta e entre com seu nome e a senha.

A pasta `dados/` é criada sozinha no primeiro uso e fica bloqueada para acesso direto. Ela não vai para o GitHub, então faça backup dela pelo painel da Hostinger.

Requisitos: PHP 7.4 ou superior, com cURL, e, para a captura de NFS-e, PDO SQLite e ZipArchive.
