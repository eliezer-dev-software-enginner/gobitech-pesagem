# Gobitech — Sistema de pesagem

![Identidade visual de Gobitech — Sistema de pesagem](src/main/resources/assets/balancas-gobitech-logo-1500x500.png)

Sistema desktop de pesagem de caminhões para a Balanças Gobitech, usado em uma estação
única (PC da balança), desenvolvido com JavaFX + Megalodonte, banco SQLite local.

Reescrita completa do software legado (Swing + MySQL) sobre a infraestrutura do
`plics-sw` — ver `docs/CONTEXT.md` e `docs/DECISIONS.md` para o histórico e as decisões.

## Funcionalidades

- **Pesagens por tipo**: Entrada, Saída, Avulsa e Manual (`pesagens.tipo_pesagem`), cada
  uma com comportamento próprio de captura/digitação dos pesos (tara, bruto e líquido).
  Só a **Placa** é obrigatória.
- **Balança**: leitura ao vivo do peso via **Serial** (jSerialComm) ou **TCP**, com
  botão "Capturar" para tara/bruto. Há simuladores em `scripts/` para testar a TCP sem
  hardware.
- **Saída por placa**: ao digitar a placa, puxa a última Entrada do caminhão (motorista,
  cliente, produto, tara e bruto) para só confirmar o peso de saída.
- **Descontos** (8 tipos, soma ≤ 100%) e validação **bruto ≥ tara** na camada de serviço.
- **Fotos** (frente/costas) por pesagem, capturadas de câmeras configuradas na aplicação.
- **Ticket de pesagem**: botão único **Imprimir**, com envio direto à impressora padrão do
  sistema. Em **Gerencial → Configurações**, escolha **laser** (2 vias na mesma folha A4)
  ou **térmica 80 mm** (ESC/POS). A escolha fica salva; o padrão inicial é laser.
  Os quatro formulários oferecem **Salvar e imprimir**. O ticket detalha descontos (% e Kg),
  total descontado e líquido final, sem fornecedor. O A4 tem duas vias e apresenta
  **Descontos aplicados ao produto** à direita, somente para os tipos aplicados.
- **Relatório do histórico** em PDF (pares Entrada+Saída por placa, com totais) e
  **resumo de entradas/saídas** com o layout do cliente.
- **Cadastros**: clientes, produtos, usuários, empresa (logo no ticket), conexão da
  balança, configurações.
- **Licença com validade**: gerada pelo próprio admin na tela "Gerar licença" (menu
  exclusivo de admin). Admin sempre loga; usuário comum é bloqueado com licença vencida.
- **Logs por usuário**, com o menu "Ver logs da aplicação" restrito a admin. Fora do
  modo de desenvolvimento, a aplicação tenta enviar erros, o arquivo de log e uma
  cópia do banco de dados ao **Telegram** configurado para suporte remoto; log e banco
  são enviados na abertura da aplicação quando os arquivos existem.
- **Migrações** do banco via Flyway (`src/main/resources/flyway_migrations`).

## Stack

- Java 25 (toolchain Gradle), JavaFX 25.0.1
- Megalodonte: `base-desktop`, `components`, `reactivity`, `router` e `theme`
- Persism (ORM) + SQLite (banco embutido, sem servidor)
- Flyway (schema e dados padrão)
- SLF4J/Logback, jSerialComm/jSSC (serial), escpos-coffee (térmica), PDFBox (relatórios)

Padrão de tela: `Screen` + `ViewModel` (uma pasta por entidade em `my_app/screens/`);
camada de dados: `Model` (Persism) + `Repository` (`BaseRepository`) + `Service`
(`BaseService`) em `my_app/db/`.

Todas as telas são compostas nativamente em Java com componentes Megalodonte. Cada
`Screen` mantém a composição visual próxima do respectivo `ViewModel`, sem arquivos
JSONC intermediários.

## Pré-requisitos

- JDK 25 disponível para o Gradle toolchain; os scripts de empacotamento usam
  `JAVA_HOME`.
- Variáveis opcionais: `DEV_MODE=true` (liga `-Dprism.verbose` no run), `GITHUB_TOKEN`
  (workflow de release).
- Credenciais iniciais do administrador em `.env` (a partir de `.env.example`) ou nas
  variáveis de ambiente `GOBITECH_ADMIN_LOGIN` e `GOBITECH_ADMIN_PASSWORD`.
- Dependências Gradle disponíveis nos repositórios configurados em `build.gradle.kts`:
  Maven Local, Maven Central e JitPack. Os módulos Megalodonte e `pack-utilities`
  precisam estar publicados com as coordenadas declaradas no build; este repositório
  não inclui seus fontes nem um procedimento de instalação dessas bibliotecas.

## Execução

Antes de executar, copie `.env.example` para `.env` e substitua os valores de exemplo
de `GOBITECH_ADMIN_LOGIN` e `GOBITECH_ADMIN_PASSWORD`. Alternativamente, defina essas
duas variáveis no ambiente.

```bash
./gradlew run
```

O plugin OpenJFX resolve os módulos e os nativos da plataforma para `run`; não é
necessário configurar `JAVAFX_MODULES_HOME`. Essa variável é usada somente para
construir instaladores autocontidos com `jlink`/`jpackage`.

## Live reload

Com o Megalodonte CLI instalado, execute:

```bash
megalodonte dev --project .
```

Mudanças compatíveis recompilam e atualizam as janelas gerenciadas. Mudanças
estruturais reiniciam o processo da aplicação e recuperam posição e tamanho das
janelas; o estado exclusivamente em memória é perdido nesse fallback. Alterações
em `.env` exigem reiniciar a sessão. Consulte o
[diagrama do live reload](docs/images/live-reload.svg).

## Skills para agentes

O projeto mantém cópias versionadas de `megalodonte-native-ui` e `criterioso`.
Sincronize-as após atualizar o CLI:

```bash
megalodonte skills sync --project .
```

As regras de uso ficam em [AGENTS.md](AGENTS.md).

O banco fica em `%APPDATA%\gobitech\erp.db` (Windows) ou `~/.gobitech/erp.db` (Linux).
Na primeira execução o Flyway cria o schema e o usuário admin padrão; antes de abrir a tela de
login, as credenciais são substituídas pelos valores das variáveis de ambiente ou do `.env`.

## Testes

```bash
./gradlew test
```

## Empacotamento

O instalador não contém credenciais. Para usar uma instalação, configure as credenciais no ambiente do processo ou em `%APPDATA%\Megalodonte\gobitech-pesagem\.env` (Windows) ou `~/.config/megalodonte/gobitech-pesagem/.env` (Linux):

```dotenv
GOBITECH_ADMIN_LOGIN=admin@exemplo.com
GOBITECH_ADMIN_PASSWORD=uma-senha-segura
```

O `.env` real não é versionado. No checkout de desenvolvimento, o aplicativo também lê o `.env` na raiz do projeto. Os valores são lidos ao iniciar e não entram no launcher, no instalador ou no workflow. Para notificações, configure `GOBITECH_TELEGRAM_BOT_TOKEN` e `GOBITECH_TELEGRAM_CHAT_ID` no mesmo arquivo.

A versão vive em `gradle.properties` (`appVersion` + `appPatch`). Incremente com:

```bash
python scripts/bump_version.py patch            # 1.0.1 -> 1.0.1.1 (patch)
python scripts/bump_version.py release 1.1.0    # base nova, zera o patch
```

Geração de pacotes (leem `gradle.properties` e embutem a versão no runtime como
`-Dgobitech.appVersion`):

```bash
python scripts/create-msi.py   # Windows (.msi)
python scripts/create-deb.py   # Linux (.deb)
```

Flatpak: existe a opção experimental `scripts/create-flatpak.py` (build local de teste
via flatpak-builder) — o app não usa mais auto-update nem `Main.isFlatpak`.

Os scripts mantêm três áreas separadas em `temp/`: `input/` recebe somente o JAR,
`javafx/` serve de fonte para os módulos/nativos, e `runtime/` recebe a imagem do
`jlink`. Isso impede que runtime e dependências sejam duplicados dentro de `app/` pelo
`jpackage`.

## Desenvolvimento

- Roteiro de testes manuais de pesagem: `testes-pesagem.md`
- Simulador de balança TCP: `scripts/simular_balanca_tcp.py` (e a versão manual
  `simular_balanca_tcp_manual.py`); seed de produtos: `scripts/seed_produtos.py`
- Watch/reload simples: `python dev.py` (reinicia via `gradlew run`). Requer Python
  com o pacote `watchdog` instalado; o repositório não inclui um manifesto de
  dependências Python.

## Documentação

- `docs/CONTEXT.md` — contexto, stack, estado atual e histórico do projeto
- `docs/DECISIONS.md` — decisões técnicas/negócio registradas
- `docs/TODO.md` — pendências e vistorias do desenvolvimento

## Aviso de Propriedade Intelectual e Restrições de Uso

Este software é protegido por direitos de propriedade intelectual. Sua utilização
não implica a transferência de quaisquer direitos sobre seu código-fonte,
arquitetura, identidade visual, funcionalidades ou demais materiais que o compõem.

Salvo mediante autorização expressa do autor ou nas hipóteses permitidas pela
legislação aplicável, é estritamente proibido:

- Realizar engenharia reversa, descompilação ou desmontagem do software;
- Extrair, modificar ou reproduzir seu código-fonte indevidamente;
- Replicar, copiar, clonar ou distribuir, total ou parcialmente, seus materiais proprietários;
- Remover, alterar ou ocultar os créditos de autoria e avisos de propriedade intelectual;
- Apropriar-se de seus materiais ou reivindicar indevidamente a autoria sobre eles.

Qualquer reprodução ou utilização autorizada deverá preservar os devidos créditos
ao autor original. A simples atribuição de autoria não substitui a necessidade
de autorização prévia.

O descumprimento destas disposições poderá resultar nas medidas legais cabíveis.

### Autoria e Créditos

**Autor e desenvolvedor:** Eliezer Assunção de Paulo

**GitHub:** [eliezer-dev-software-enginner](https://github.com/eliezer-dev-software-enginner)

---

© 2026 Eliezer Assunção de Paulo. Todos os direitos reservados.
