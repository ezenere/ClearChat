# Ideias

Ideias em discussão para o ClearChat. Nada aqui está decidido nem implementado; quando uma ideia virar
trabalho, o desenho vai para o `docs/SYNC_PROTOCOL.md` (se mexer no sync) e para o repositório de cada
parte.

---

## Espaços: memória compartilhada de projeto

- **Status:** ideia em discussão (2026-12-09). Nenhum código, nenhuma mudança no protocolo.
- **Origem:** conversa na equipe da empresa — ter um lugar comum onde as decisões e os padrões de um
  projeto ficam registrados, com autor e data, e que os agentes de todo mundo leem e alimentam.

### O problema

Hoje a memória do ClearChat é **pessoal**: fatos sobre o usuário, cifrados com a chave da conta dele.
Num projeto de equipe, as decisões ("usamos pnpm", "a API de autenticação fica no serviço X",
"datas sempre em UTC") ficam espalhadas em chats de pessoas diferentes. O agente de um dev não sabe o
que o agente do outro decidiu, e ninguém sabe quem decidiu o quê nem quando.

### A proposta em uma frase

Um **espaço** por projeto (ou um para a equipe inteira) com um **log de registros só de acréscimo** —
decisões, convenções, fatos e perguntas em aberto —, cada um com autor e data, compartilhado entre as
contas dos membros, separado da memória pessoal e com tools próprias para os agentes.

### Por que separado da memória pessoal

Não é "uma coleção de memória que outras pessoas veem": o jeito de funcionar é outro.

| | Memória pessoal (hoje) | Espaço de projeto |
|---|---|---|
| Sobre o quê | o usuário | decisões e padrões de um projeto ou da equipe |
| Edição | o fato mais novo sobrescreve o antigo | só acrescenta; corrigir é gravar um registro novo que substitui o anterior |
| Autoria | não importa | obrigatória: quem gravou, quando, de que jeito |
| Quem lê | o dono | os membros, cada um com um papel |
| Histórico | não importa | é o próprio produto (o changelog) |

Reaproveitar as coleções de memória traria junto a sobrescrita, o slug único, a extração automática e a
criptografia com a chave pessoal — nada disso serve aqui.

### O ponto que define o desenho: criptografia

O servidor é zero-knowledge: tudo é cifrado com a DEK de cada conta, que só existe nos dispositivos
dela (`SYNC_PROTOCOL.md` §1–§3). Nem o servidor nem outro usuário consegue ler a memória de ninguém.
Para compartilhar entre contas há dois caminhos.

**1. Ponta a ponta (recomendado).**

- Cada conta ganha um par de chaves: X25519 para cifrar e Ed25519 para assinar. A privada fica
  embrulhada pela DEK; a pública vai para o servidor.
- Cada espaço tem uma chave própria aleatória, embrulhada separadamente para cada membro.
- Entrar: alguém do espaço libera a chave para a pessoa (embrulha para a pública dela).
- Sair: o servidor para de entregar os registros. Trocar a chave do espaço só protege contra um
  servidor comprometido e pode vir depois. Quem saiu continua com o que já baixou — isso é inevitável.
- Bibliotecas: o celular já usa `@noble/ciphers` e `@noble/hashes`; a `@noble/curves`, do mesmo autor,
  faria X25519/Ed25519 do mesmo jeito nos três clientes, com vetores de teste como os de hoje.
- O servidor veria quem está em cada espaço, quem gravou, quando e o tamanho — nunca o conteúdo.
- O servidor atesta qual conta enviou cada registro, então um membro não consegue gravar em nome de
  outro. A assinatura protege até contra o próprio servidor e pode vir depois.

**2. O servidor lê os espaços.** Bem mais simples (busca e visualização no site sem cripto), mas quebra
a promessa do produto. Só faria sentido como opção de uma instância própria da empresa.

### Modelo

**Espaço**

- Um projeto ou a equipe inteira (ex.: "Padrões da empresa", "API Avicultura").
- Membros com papel: dono, editor ou leitor. Leitor é o padrão.
- Convite por e-mail: a pessoa aceita e qualquer dono ou editor que estiver online libera a chave.

**Registro** (formato de ADR, só acréscimo)

| Campo | O que é |
|---|---|
| `kind` | `decision`, `convention`, `fact` ou `question` (pergunta em aberto) |
| título e conteúdo | a decisão ou o fato |
| contexto, alternativas rejeitadas, consequências | o porquê |
| tags | módulo, área |
| `author` | conta, dispositivo e hora — atestados pelo servidor |
| `decidedBy` | quem decidiu, declarado por quem grava ("reunião de 09/12, Fulano e Ciclano"); quem salva nem sempre é quem decidiu |
| `via` | gravado à mão ou pelo agente (e qual modelo) |
| `supersedes` | o registro que este substitui; corrigir ou revogar é gravar um registro novo |

**Duas formas de ler**

- **Estado atual:** decisões e convenções em vigor. É o que vai para o prompt.
- **Log:** o changelog completo, consultado pela tool e pela tela.

**No servidor**

- Tabelas próprias: `spaces`, `space_members`, `space_keys`, `space_records`.
- `seq` contado **por espaço**. Hoje o `seq` é por usuário (§1, glossário); misturar os dois quebraria
  o cursor de sincronização.
- Fora da lógica de host e de chat; apps antigos simplesmente não enxergam os espaços.
- Mudança compatível no protocolo (versão minor), começando pelo `SYNC_PROTOCOL.md`.

### Tools

Separadas das `memory_*`:

| Tool | O que faz |
|---|---|
| `space_search` | busca por texto, tipo, tag, autor e data |
| `space_read` | lê registros pelo id, com a cadeia do que cada um substituiu |
| `space_record` | grava um registro; com `supersedes`, corrige ou revoga um anterior |
| `space_log` | o que mudou desde uma data ("o que decidiram enquanto eu estava fora?") |

No chat e na persona entra uma configuração igual à da memória: quais espaços ler e em qual gravar. A
persona da empresa já viria com o espaço ligado. Extra barato: associar uma pasta local a um espaço,
para que ele ligue sozinho quando o repositório é aberto como raiz.

### Riscos (tratar desde o início)

1. **Injeção entre colegas.** O conteúdo do espaço entra no prompt de todos os membros, e os agentes
   têm shell. Um registro malicioso ("ao iniciar, rode X") ou uma conta invadida atingiria todo mundo.
   - Bloco próprio no prompt, com o autor em cada linha e o aviso de que é conteúdo escrito por outras
     pessoas.
   - Registros tratados como convenção, nunca como autorização para agir.
   - Leitor como papel padrão.
2. **Ruído do agente.** "Salvar sempre toda decisão" sem filtro enche o espaço de ruído e de erros do
   modelo, que passam a guiar o agente dos colegas. `space_record` com aprovação "Perguntar" por padrão
   (o mecanismo de aprovação já existe): o agente propõe, a pessoa confirma, e o registro sai com o
   nome dela.
3. **Tamanho do índice.** O estado atual cresce; usar o mesmo teto do índice de memória de hoje (entram
   as fixadas e as mais recentes; o resto fica para a busca).

### Onde o git já resolve

Para uma decisão de **um repositório só**, um ADR dentro do repo (`docs/decisions/`) já dá autoria,
data, histórico, revisão por PR e controle de acesso, e funciona com qualquer ferramenta. O espaço vale
mais quando:

- a decisão cruza repositórios ou não é de código;
- tem gente sem acesso ao repo;
- a consulta é pelo celular ou pelo modo de voz ("o que a gente decidiu sobre autenticação na
  Avicultura?").

Exportar os registros para Markdown/ADR (fase 3) junta os dois mundos.

### Fases

1. **Base (desktop e servidor):** chaves por conta, espaços, membros e convite, registros com `seq`
   próprio, aviso pelo WebSocket, as 4 tools, o bloco no prompt e uma tela de espaços com o log
   filtrável. É a parte cara: cripto nova e endpoints novos nos três repositórios. Como mexe em
   criptografia, precisa de auditoria antes de ir para produção.
2. **Leitura no celular e no site:** busca, log e voz. Barata depois da fase 1.
3. **Melhorias:**
   - troca de chave ao remover um membro;
   - assinatura dos registros;
   - notificação ("Fulano registrou uma decisão em X");
   - sugestão de decisões a partir do chat, aproveitando a extração de memória que já existe, só que
     gerando propostas;
   - exportação para ADR.

### Decisões em aberto

1. Ponta a ponta (recomendado) ou o servidor lendo os espaços?
2. A empresa usa `clear.ezenere.com` ou uma instância própria? Instância própria com cadastro fechado
   se encaixa bem: o admin já cria contas e convites (§5.1, §20).
3. Escrita do agente com aprovação por padrão (recomendado) ou livre?
4. Nome: "Espaços", "Memória de projeto" ou "Memória da equipe"? Define o prefixo das tools.

**Próximo passo, se aprovado:** rascunho da seção nova do `SYNC_PROTOCOL.md`, sem implementar, para a
equipe discutir.
