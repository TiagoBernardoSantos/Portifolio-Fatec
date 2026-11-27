# 🚀 API 6º Semestre - 2026/2

🏢 **Empresa Parceira:** Akaer

🔗 **Repositórios:** [API-6SEM](https://github.com/DenariusData/API-6SEM) (principal, com documentação) · [Backend](https://github.com/DenariusData/API-6SEM-BACKEND) · [Frontend](https://github.com/DenariusData/API-6SEM-FRONTEND)

---

## 📌 Resumo do Projeto

> **AkaVision** — classificador e consulta inteligente de documentos técnicos — recebe, classifica e indexa os documentos da empresa e permite fazer perguntas em linguagem natural, com respostas da IA sempre citando o documento, a revisão e a página de origem. Tudo roda em infraestrutura local, com controle de acesso por nível de sigilo e conformidade com a LGPD.

---

## ⚠️ Problema

> A Akaer lida com um grande volume de documentos técnicos (normas, procedimentos, manuais, boletins). Hoje um profissional precisa ler cada documento, relacioná-lo manualmente a normas e a outros documentos do acervo e atribuir etiquetas para facilitar buscas futuras. É um processo de horas, sujeito a erros, e que ainda precisa respeitar quem pode ver cada documento.

---

## 💡 Solução

> Uma plataforma web de **upload, validação, classificação e consulta** de documentos. Os documentos aprovados são divididos em trechos e indexados com **embeddings (bge-m3)** no **PostgreSQL + pgvector**; as perguntas são respondidas por um modelo local (**llama3.2 via Ollama**) usando só os trechos que o usuário pode ver (**RAG**). Nenhum documento sai da rede da empresa. Os dados pessoais ficam em um **banco separado**, e o sistema tem **log de auditoria imutável**, **termos de consentimento** e **exclusão de conta**, atendendo à LGPD.

**Funcionalidades:**
- Upload de documento com os 16 metadados obrigatórios e taxonomia de três níveis (Área → Categoria → Subcategoria)
- Fluxo de publicação: Upload → Classificação → Validação → Disponível (quem envia não aprova o próprio documento)
- Níveis de sigilo: Público, Interno, Restrito e Confidencial, com permissão por usuário + área + nível
- Perguntas em linguagem natural, com resposta separada em "Extraído do documento" e "Interpretação da IA"
- Visualizador seguro com marca d'água de quem está consultando
- LGPD: banco de dados pessoais separado, consentimento, exportação de dados, exclusão física da conta, log imutável e alertas de segurança

<details>
<summary><b>Tela — resposta da IA com fonte</b></summary>
<br>

![Resposta da IA](evidencias/6-semestre/resposta-ia.png)

</details>

---

## 🛠 Tecnologias Adotadas

**Python + Django | PostgreSQL (x2) + pgvector | Ollama (bge-m3 e llama3.2) | Vue 3 + Vite | pytest + Vitest | GitHub Actions | SonarQube Cloud | Docker | Jira**

- **Python + Django 5.2**: API REST, regras de negócio, fluxo de validação e logs.
- **PostgreSQL (dois bancos)**: `default` com documentos, trechos, embeddings e logs; `credenciais_db` só com dados pessoais (separação exigida pela LGPD).
- **pgvector (índice HNSW)**: busca semântica nos trechos dos documentos.
- **Ollama**: modelos de embeddings (bge-m3) e de geração (llama3.2) executados localmente.
- **PyMuPDF + Pillow**: conversão das páginas do PDF em imagem e marca d'água.
- **Vue 3 + Vite**: telas do portal.
- **pytest / Vitest**: testes unitários e de integração do backend e do frontend.
- **GitHub Actions + SonarQube Cloud**: integração contínua e análise de qualidade.
- **Docker Compose**: bancos de dados locais.
- **Jira (Scrum)**: backlog, sprints e acompanhamento das tarefas (projeto AKA).

---

## 👨‍💻 Contribuições Individuais

Neste projeto fui **Scrum Master** e também **Dev Team**. Na parte de processo, organizei o fluxo de trabalho do time; no desenvolvimento, trabalhei principalmente no **banco de documentos**, no **visualizador seguro**, na **busca da IA** e no épico de **Privacidade e LGPD**. Abaixo estão as entregas, com o código que escrevi e o link do pull request.

### 🧭 1. Scrum Master e processo de desenvolvimento

- Conduzi os ritos do time (planning, review e retrospectiva), a distribuição das tarefas no Jira e os relatórios semanais de acompanhamento ("Acompanhamento 6BD") enviados ao professor, com a tarefa, as datas e o PR de cada integrante.
- Revisei e aprovei os pull requests do time, conferindo cada um contra os **critérios de aceite** do card no Jira.
- Defini e documentei o processo de desenvolvimento: **Git Flow simplificado** (`main` + `develop` + uma branch por tarefa), **Conventional Commits** com o código da tarefa (`feat: AKA-80 ...`), **squash merge** nos PRs de tarefa e aprovação obrigatória configurada no GitHub — [estrategia-branch.md](https://github.com/DenariusData/API-6SEM/blob/main/docs/estrategia-branch.md) · [DoR e DoD](https://github.com/DenariusData/API-6SEM/blob/main/docs/dor-dod.md)
- Criei a **primeira versão do CI** (GitHub Actions com lint em Ruff), o **modelo de pull request** e a **validação automática do título do PR** — [`e0f3ce5`](https://github.com/DenariusData/API-6SEM-BACKEND/commit/e0f3ce5fda35bb95d2a0f2e279b3291fdbd7acd1) · [PR #1](https://github.com/DenariusData/API-6SEM-BACKEND/commit/4e0b8445624c1b7420e85008fa88cdd5daa6dd19)
- Apresentei ao professor a parte de **Integração Contínua** do processo de DevOps do time, justificando as escolhas (por que Git Flow, por que padrão de commit, por que automatizar em vez de só combinar).

<details>
<summary><b>Workflow do GitHub Actions — validação do título do PR (pr-title-check.yml)</b></summary>

```yaml
name: PR Title Check

on:
  pull_request:
    types: [opened, edited, reopened]

jobs:
  check-title:
    runs-on: ubuntu-latest
    steps:
      - name: Check PR title
        uses: amannn/action-semantic-pull-request@v5
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          types: |
            feat
            fix
            docs
            style
            refactor
            perf
            test
            chore
            ci
            build
          requireScope: false
          subjectPattern: ^[A-Z].*[a-zA-Z0-9]$
          subjectPatternError: |
            O título do PR deve começar com letra maiúscula e não terminar com pontuação/espaço.
            Exemplo válido: "feat: Add login screen"
```

> Como o merge é *squash*, o título do PR vira o commit da `develop`; validar o título garante que o histórico siga o padrão mesmo com seis pessoas commitando.

</details>

### 🗂️ 2. Banco de documentos e taxonomia (AKA-14)

Modelei o banco de documentos: a entidade `Documento` com os metadados obrigatórios, a taxonomia de três níveis (Área → Categoria → Subcategoria), as tabelas de apoio (tipo, nível de sigilo, idioma) e a relação N:N entre documento e área, em que **exatamente uma área é a principal** (decisão D5 do PO). Também desenhei o modelo físico e escrevi a documentação da modelagem.

🔗 [PR #7 — Add document and taxonomy models](https://github.com/DenariusData/API-6SEM-BACKEND/commit/12d5d53bfc8e7f5c8d3c1bba7412756d4c6e2347) · Documento: [modelagem-dados.md](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/docs/modelagem-banco/modelagem-dados.md)

Uma decisão que tomei aqui: o `UniqueConstraint` do Django só impede **duas** áreas principais, mas não garante que exista **uma**. Por isso a regra foi para o próprio banco, com *constraint triggers* adiadas para o fim da transação (assim dá para inserir o documento e as áreas na mesma transação).

<details>
<summary><b>Código em PL/pgSQL — trigger que garante exatamente uma área principal (0003_area_principal_trigger.py)</b></summary>

```sql
CREATE OR REPLACE FUNCTION fn_check_documento_area_principal()
RETURNS TRIGGER AS $$
DECLARE
    v_doc_id UUID := COALESCE(NEW.documento_id, OLD.documento_id);
    v_count  INT;
BEGIN
    IF NOT EXISTS (SELECT 1 FROM documento WHERE id = v_doc_id) THEN
        RETURN NULL;
    END IF;

    SELECT count(*) INTO v_count FROM documento_area
    WHERE documento_id = v_doc_id AND is_principal = TRUE;

    IF v_count <> 1 THEN
        RAISE EXCEPTION 'Documento % deve ter exatamente uma área principal (encontradas: %)', v_doc_id, v_count;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- DEFERRABLE INITIALLY DEFERRED: a checagem roda no COMMIT,
-- depois que o documento e todas as suas áreas foram gravados
CREATE CONSTRAINT TRIGGER trg_documento_area_principal
AFTER INSERT OR UPDATE OR DELETE ON documento_area
DEFERRABLE INITIALLY DEFERRED
FOR EACH ROW EXECUTE FUNCTION fn_check_documento_area_principal();
```

</details>

<details>
<summary><b>Código em Python — relação documento × área com área principal única (documento.py)</b></summary>

```python
class DocumentoArea(models.Model):
    documento = models.ForeignKey(Documento, on_delete=models.CASCADE)
    area = models.ForeignKey(Area, on_delete=models.CASCADE)
    is_principal = models.BooleanField(default=False)

    class Meta:
        app_label = "core_api"
        db_table = "documento_area"
        constraints = [
            # o mesmo documento não entra duas vezes na mesma área
            models.UniqueConstraint(
                fields=["documento", "area"], name="uq_documento_area"
            ),
            # índice único parcial: no máximo uma linha principal por documento
            models.UniqueConstraint(
                fields=["documento"],
                condition=models.Q(is_principal=True),
                name="uq_documento_area_principal",
            ),
        ]
```

</details>

<details>
<summary><b>Modelo físico do banco de documentos</b></summary>
<br>

![Modelo físico do AkaVision](evidencias/6-semestre/modelo-fisico.jpeg)

> Versão atual do modelo: comecei a modelagem no AKA-14 e ela foi sendo ampliada pelo time nas sprints seguintes (validação, permissões, chunks e embeddings, logs).

</details>

### 🧪 3. Teste do modelo de embeddings local (AKA-95)

Como a decisão D1 proíbe chamar APIs externas de IA, escrevi um comando que testa se o **bge-m3 roda na máquina local**: confere que o Ollama está em `localhost`, mede o tempo por trecho e em lote, a memória usada e se rodou em CPU ou GPU, compara os vetores com os gerados no Colab (similaridade mínima de 0,98) e gera um resumo em Markdown para a wiki.

🔗 [PR #17 — add script to test bge-m3 locally](https://github.com/DenariusData/API-6SEM-BACKEND/commit/93c070241f50fe5c53f84a22a31473d6eee51b18)

### 🖼️ 4. Visualizador seguro com marca d'água (AKA-48)

O navegador **nunca recebe o PDF original**: cada página é convertida em PNG (PyMuPDF, 150 dpi) e recebe, na hora da resposta, uma marca d'água com o nome e o e-mail de quem está vendo, a data/hora e o identificador do documento. Cuidados que tomei:

- **Path traversal:** só o nome do arquivo é usado (`Path(...).name`), o caminho final precisa estar dentro da pasta privada e os primeiros bytes precisam ser `%PDF`.
- **Cache só da página sem marca:** a marca muda por usuário e por horário, então ela é aplicada a cada resposta sobre a página que fica em cache.
- **Fonte com acentos:** usei a Helvetica que vem dentro do PyMuPDF, porque a fonte padrão do Pillow não tem acentos ("João" sairia "Jo□o").

🔗 [PR #27 — Add secure document viewer with user watermark](https://github.com/DenariusData/API-6SEM-BACKEND/commit/627663ecf8ad1928804d25d1a0e51398ab6e7b55)

<details>
<summary><b>Código em Python — marca d'água na diagonal (visualizacao.py)</b></summary>

```python
def aplicar_marca_dagua(imagem: Image.Image, texto: str) -> Image.Image:
    """Devolve uma cópia da imagem com `texto` repetido na diagonal pela
    página inteira, em cinza com ~20% de opacidade (texto continua legível)."""
    base = imagem.convert("RGBA")
    largura, altura = base.size
    fonte = _fonte()

    # Desenha numa camada maior que a página, gira e recorta no centro: assim a
    # diagonal cobre os cantos.
    lado = int(math.hypot(largura, altura)) + 1
    camada = Image.new("RGBA", (lado, lado), (0, 0, 0, 0))
    desenho = ImageDraw.Draw(camada)

    linha = f"{texto}     "
    x0, y0, x1, y1 = desenho.textbbox((0, 0), linha, font=fonte)
    largura_texto, altura_texto = max(x1 - x0, 1), max(y1 - y0, 1)
    passo_y = altura_texto * 4
    cor = (*COR_MARCA, OPACIDADE_MARCA)

    for i, y in enumerate(range(0, lado, passo_y)):
        deslocamento = (i % 2) * (largura_texto // 2)
        for x in range(-deslocamento, lado, largura_texto):
            desenho.text((x, y), linha, font=fonte, fill=cor)

    camada = camada.rotate(ANGULO_MARCA, resample=Image.BICUBIC)
    esquerda, topo = (lado - largura) // 2, (lado - altura) // 2
    camada = camada.crop((esquerda, topo, esquerda + largura, topo + altura))
    return Image.alpha_composite(base, camada).convert("RGB")


@lru_cache(maxsize=128)
def _pagina_sem_marca(caminho_str: str, versao: int, numero: int) -> bytes:
    """PNG da página `numero` (1-based), SEM marca d'água. É o que fica em
    cache: a marca é aplicada a cada resposta. `versao` (mtime do arquivo)
    entra na chave para o cache mudar se o arquivo for trocado."""
    with pymupdf.open(caminho_str) as pdf:
        pixmap = pdf[numero - 1].get_pixmap(dpi=DPI)
        return pixmap.tobytes("png")
```

</details>

<details>
<summary><b>Tela — visualizador com marca d'água</b></summary>
<br>

![Visualizador seguro](evidencias/6-semestre/visualizador.png)

</details>

### 🔎 5. Busca e IA usando só documentos disponíveis (AKA-51)

A busca vetorial passou a considerar apenas documentos **aprovados** (`Documento.objects.disponiveis()`), junto com a base pública de normas. O problema técnico: o índice **HNSW** do pgvector percorre os vizinhos mais próximos e só **depois** aplica o filtro. Sem ajuste, ele entrega só 40 candidatos e, se a maioria for de documentos não aprovados, a busca volta vazia. Resolvi ligando a **busca iterativa** do pgvector 0.8 (`hnsw.iterative_scan = relaxed_order`) só na transação da consulta, pedindo mais candidatos e refazendo a ordem final pela similaridade. Medi também o `strict_order`, que resolvia o problema mas ficou cerca de 10 vezes mais lento no p95.

Também incluí o `documento_id` em cada fonte da resposta, para o botão "Ver documento" do chat abrir o visualizador.

🔗 [PR #30 — Search and AI only use available documents](https://github.com/DenariusData/API-6SEM-BACKEND/commit/c39df1b22e0f31c291d36b5dc2978336e68a4221) (com 362 linhas de testes)

<details>
<summary><b>Código em Python — busca vetorial filtrada com pgvector (busca_vetorial.py)</b></summary>

```python
def _configurar_indice():
    """Liga a busca iterativa do HNSW só nesta transação (SET LOCAL)."""
    try:
        with transaction.atomic(), connection.cursor() as cursor:
            cursor.execute("SET LOCAL hnsw.iterative_scan = relaxed_order")
        return
    except DatabaseError:
        _avisar_uma_vez("iterativa", "pgvector sem hnsw.iterative_scan ...")
    try:
        # paliativo para pgvector antigo: mais candidatos do índice
        with transaction.atomic(), connection.cursor() as cursor:
            cursor.execute(f"SET LOCAL hnsw.ef_search = {EF_SEARCH_SEM_ITERATIVA}")
    except DatabaseError:
        pass  # sem índice HNSW, o Postgres faz a busca exata


def _trechos_do_sistema(vetor, k, modelo):
    embeddings = (
        EmbeddingVersion.objects.filter(
            vigente=True,
            modelo=modelo,  # vetores de modelos diferentes não se comparam
            chunk__documento__in=Documento.objects.disponiveis(),
        )
        .select_related("chunk__documento")
        .annotate(distancia=CosineDistance("embedding", vetor))
        .order_by("distancia")[:k]
    )
    ...


def buscar_por_vetor(vetor, k, modelo):
    """Os k trechos mais parecidos com `vetor`, entre documentos disponíveis
    e a base pública. Cada fonte traz os seus melhores candidatos;
    juntar, ordenar e cortar dá o top-k geral."""
    candidatos = k * FATOR_CANDIDATOS
    with transaction.atomic():
        _configurar_indice()
        trechos = _trechos_do_sistema(
            vetor, candidatos, modelo
        ) + _trechos_da_base_publica(vetor, candidatos, modelo)
    trechos.sort(key=lambda t: t["similaridade"], reverse=True)
    return trechos[:k]
```

</details>

### 🔒 6. Log de auditoria imutável (AKA-80 — LGPD)

O log de acesso e o log de auditoria passaram a ser **somente de inclusão**: nenhuma linha pode ser alterada nem apagada, por ninguém. A proteção ficou em duas camadas:

1. **Banco (a que vale):** trigger `BEFORE UPDATE OR DELETE` nas tabelas `log_acesso` e `log_auditoria` recusa a operação, venha do ORM, do admin, do shell ou de SQL direto.
2. **Aplicação:** um *mixin* faz `save()` de linha existente, `delete()`, `update()` e `delete()` em massa levantarem erro antes de chegar no banco, para o erro aparecer cedo e claro.

Também tirei o **IP** do log (é dado pessoal e o requisito pede auditoria sem dado pessoal) e troquei o `CASCADE` por `DO_NOTHING` sem constraint, para o log **sobreviver à exclusão** do documento e do usuário, guardando só os ids. Os testes de integração cobrem os quatro critérios de aceite, inclusive SQL direto fora do ORM.

🔗 [PR #45 — make access and audit logs append-only](https://github.com/DenariusData/API-6SEM-BACKEND/commit/b2a8eccd855bd5e3ef09d84f690b739da52a29a2)

<details>
<summary><b>Código em PL/pgSQL — trigger que bloqueia alteração e exclusão do log (0010_log_imutavel.py)</b></summary>

```sql
CREATE OR REPLACE FUNCTION fn_log_imutavel() RETURNS trigger AS $$
BEGIN
    RAISE EXCEPTION 'O log % é só de inclusão: não pode ser alterado nem apagado (AKA-80).', TG_TABLE_NAME
        USING ERRCODE = 'insufficient_privilege';
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_log_acesso_imutavel ON log_acesso;
CREATE TRIGGER trg_log_acesso_imutavel
    BEFORE UPDATE OR DELETE ON log_acesso
    FOR EACH ROW EXECUTE FUNCTION fn_log_imutavel();

DROP TRIGGER IF EXISTS trg_log_auditoria_imutavel ON log_auditoria;
CREATE TRIGGER trg_log_auditoria_imutavel
    BEFORE UPDATE OR DELETE ON log_auditoria
    FOR EACH ROW EXECUTE FUNCTION fn_log_imutavel();
```

</details>

<details>
<summary><b>Código em Python — mixin que bloqueia alteração na aplicação (log_imutavel.py)</b></summary>

```python
class LogImutavelQuerySet(models.QuerySet):
    def update(self, **kwargs):
        raise LogImutavelError(self.model._meta.db_table)

    def delete(self):
        raise LogImutavelError(self.model._meta.db_table)

    def bulk_update(self, objs, fields, batch_size=None):
        raise LogImutavelError(self.model._meta.db_table)

    def update_or_create(self, defaults=None, create_defaults=None, **kwargs):
        raise LogImutavelError(self.model._meta.db_table)


class LogImutavelMixin(models.Model):
    objects = LogImutavelQuerySet.as_manager()

    class Meta:
        abstract = True

    def save(self, *args, **kwargs):
        # só INSERT: correção de registro errado é uma linha nova
        if not self._state.adding or kwargs.get("force_update"):
            raise LogImutavelError(self._meta.db_table)
        super().save(*args, **kwargs)

    def delete(self, *args, **kwargs):
        raise LogImutavelError(self._meta.db_table)
```

</details>

### 📋 7. Consulta do log de auditoria com exportação (AKA-81)

Fiz o endpoint e a tela (só para administrador) que juntam as **duas trilhas** (auditoria e acesso a documentos) numa lista só, com filtros por usuário, período e ação, paginação e **exportação em CSV**. Detalhes:

- As duas tabelas têm colunas diferentes; para o `UNION ALL` funcionar no Django, anotei as mesmas colunas, na mesma ordem, nos dois lados.
- Como o log guarda só o id (pseudonimização), o nome é buscado no banco de credenciais **uma vez por página** (ou por lote de 500 na exportação). Usuário excluído aparece como "Usuário removido".
- O CSV sai em UTF-8 com BOM e ponto e vírgula, para abrir direto no Excel em português, e as células são protegidas contra **CSV injection** (valor que começa com `=`, `+`, `-` ou `@`).
- Corrigi os apontamentos de confiabilidade do SonarCloud no backend e no frontend antes do merge.

🔗 Backend: [PR #56](https://github.com/DenariusData/API-6SEM-BACKEND/commit/106f4f93f581d66e0f3b5250a631ed8870ca52d4) · Frontend: [PR #44 — audit log screen](https://github.com/DenariusData/API-6SEM-FRONTEND/commit/5b08f7c6d03d3bb8adedde94c3f85366a4362449)

<details>
<summary><b>Código em Python — UNION das duas trilhas do log (consulta_auditoria.py)</b></summary>

```python
def consultar(filtros):
    """Queryset único (UNION) das duas trilhas, já filtrado e ordenado do
    mais recente para o mais antigo."""
    acao = filtros.get("acao")
    auditoria = acessos = None

    if acao is None or acao in AcaoAuditoria.values:
        auditoria = _colunas(
            _filtrar(LogAuditoria.objects.all(), filtros, "usuario_id"),
            origem=Value(ORIGEM_AUDITORIA, CharField()),
            entidade=F("entidade"),
            registro_id=F("registro_id"),
        )

    if acao is None or acao in AcaoAcesso.values:
        acessos = _colunas(
            _filtrar(LogAcesso.objects.all(), filtros, "usuario_id"),
            origem=Value(ORIGEM_ACESSO, CharField()),
            entidade=Value(EntidadeAuditoria.DOCUMENTO, CharField()),
            registro_id=Cast("documento_id", CharField()),
        )

    if auditoria is None:
        consulta = acessos
    elif acessos is None:
        consulta = auditoria
    else:
        consulta = auditoria.union(acessos, all=True)
    return consulta.order_by("-l_criado_em", "-l_id")


def _celula(valor) -> str:
    """Texto seguro para planilha: célula que começa com =, +, - ou @ vira
    fórmula no Excel (CSV injection), então ganha um apóstrofo na frente."""
    texto = "" if valor is None else str(valor)
    if texto[:1] in ("=", "+", "-", "@", "\t", "\r"):
        return "'" + texto
    return texto
```

</details>

<details>
<summary><b>Código em JavaScript — serviço da tela de auditoria (auditoria.js)</b></summary>

```javascript
/** Query string só com os filtros preenchidos. */
export function consultaDosFiltros({ usuario, de, ate, acao } = {}, page) {
  const params = new URLSearchParams();
  Object.entries({ usuario, de, ate, acao, page }).forEach(([chave, valor]) => {
    if (valor !== undefined && valor !== null && valor !== '') params.append(chave, valor);
  });
  const qs = params.toString();
  return qs ? `?${qs}` : '';
}

export function listarLogsAuditoria(filtros, page = 1) {
  return apiFetch(`/api/auditoria/logs/${consultaDosFiltros(filtros, page)}`);
}

export function exportarLogsAuditoriaCsv(filtros) {
  return apiFetchArquivo(`/api/auditoria/logs/exportar/${consultaDosFiltros(filtros)}`);
}
```

</details>

<details>
<summary><b>Tela — log de auditoria</b></summary>
<br>

![Log de auditoria](evidencias/6-semestre/auditoria.png)

</details>

### 🛡️ 8. Consentimento, exclusão de conta e alertas de segurança (LGPD)

Depois da Review da Sprint 3 fiquei com o restante dos requisitos de LGPD, cada um com backend, frontend e testes de integração:

| Entrega | O que faz | Pull requests |
|---------|-----------|---------------|
| **Termos e consentimento** (AKA-109) | Termos obrigatórios e opcionais, com versão. Termo obrigatório só pode ser aceito; o opcional pode ser aceito, recusado e revogado depois. Cada resposta é uma linha nova (nunca editada) e vai para o log. Nova versão do termo volta a ficar pendente. O administrador cadastra termos. | [Back #65](https://github.com/DenariusData/API-6SEM-BACKEND/commit/9d1282f0d16fa8e5de291027d9443b80fef7f45a) · [Front #50](https://github.com/DenariusData/API-6SEM-FRONTEND/commit/510dec13178ae8784bd6da956693cdbdee0aed87) |
| **Exclusão física da conta** (AKA-110) | O próprio usuário (confirmando a senha) ou o administrador apaga a conta **de verdade** no banco de credenciais. Logs e documentos ficam, mas passam a mostrar "Usuário removido"; perguntas feitas à IA são apagadas e o perfil é descaracterizado. | [Back #63](https://github.com/DenariusData/API-6SEM-BACKEND/commit/440c48bb3522c8e22bf603d9ac882ec0f3548b3d) · [Front #49](https://github.com/DenariusData/API-6SEM-FRONTEND/commit/c7f858f75226a52a3cf3d7fa6b1d381844989abc) |
| **Alertas de segurança por e-mail** (AKA-78) | Avisa os administradores quando um usuário é bloqueado por senha errada, quando alguém passa do limite de visualizações em pouco tempo (no máximo 1 alerta por janela) ou quando muitos arquivos da pasta de uploads mudam de uma vez. O e-mail leva só tipo, horário e id, sem dado pessoal. | [Back #64](https://github.com/DenariusData/API-6SEM-BACKEND/commit/46d5cdb57e7d39715ad4c8a29e829b2bb56d96a6) |
| **Acervo** (AKA-108) | Lista os documentos disponíveis para o usuário, com busca, numa aba da tela de documentos. | [Back #61](https://github.com/DenariusData/API-6SEM-BACKEND/commit/250efa9c81e3a715044ca0951faf9e0c1855b9f1) · [Front #47](https://github.com/DenariusData/API-6SEM-FRONTEND/commit/f8ca83806932a6ad2ae16ef890a8b52173531888) |

<details>
<summary><b>Código em Python — exclusão física da conta em dois bancos (exclusao_conta.py)</b></summary>

```python
def excluir_conta(usuario_id, excluido_por_id) -> None:
    """Apaga fisicamente o usuário `usuario_id`. `excluido_por_id` é quem pediu
    (ele mesmo ou um administrador) e vai para o log."""
    usuario = Usuario.objects.using("credenciais_db").filter(id=usuario_id).first()
    if usuario is None:
        raise UsuarioNaoEncontrado()

    # uma transação em cada banco: ou tudo acontece, ou nada
    with (
        transaction.atomic(using="default"),
        transaction.atomic(using="credenciais_db"),
    ):
        # Perguntas (o texto pode ter dado pessoal) e permissões do titular.
        RegistroPergunta.objects.filter(usuario_id=usuario.id).delete()
        UsuarioPermissaoArea.objects.filter(usuario_id=usuario.id).delete()
        # O perfil fica (documentos apontam para ele), mas descaracterizado.
        PerfilOperacional.objects.filter(usuario_id=usuario.id).update(
            matricula=_matricula_removida(usuario.id),
            cargo="",
            avatar=AVATAR_PADRAO,
            allowed_menus=[],
        )
        usuario.delete(using="credenciais_db")
        registrar_acao(
            excluido_por_id,
            AcaoAuditoria.EXCLUIDO,
            EntidadeAuditoria.USUARIO,
            usuario_id,
        )
```

</details>

<details>
<summary><b>Código em Python — termo obrigatório pendente (termos.py)</b></summary>

```python
def _com_ultima_resposta(qs, usuario_id):
    # a resposta que vale é a mais recente (AceiteTermo é só de inclusão)
    ultima = AceiteTermo.objects.filter(usuario_id=usuario_id, termo=OuterRef("pk"))
    return qs.annotate(
        ultima_resposta=Subquery(ultima.values("aceito")[:1]),
        respondido_em=Subquery(ultima.values("criado_em")[:1]),
    )


def tem_obrigatorio_pendente(usuario_id) -> bool:
    """Obrigatório sem resposta OU cuja última resposta não foi de aceite."""
    return (
        _com_ultima_resposta(_ativos().filter(obrigatorio=True), usuario_id)
        # exclude(ultima_resposta=True) deixaria de fora o NULL (sem resposta).
        .filter(Q(ultima_resposta__isnull=True) | Q(ultima_resposta=False))
        .exists()
    )
```

</details>

<details>
<summary><b>Código em Python — alerta de acessos em massa (alertas.py)</b></summary>

```python
def verificar_acessos(usuario_id) -> bool:
    """Depois de gravar uma visualização: se o usuário passou do limite na
    janela, avisa (uma vez por janela). Devolve True se alertou."""
    janela = timezone.timedelta(minutes=settings.ALERTA_ACESSOS_JANELA_MIN)
    inicio = timezone.now() - janela
    acessos = LogAcesso.objects.filter(
        usuario_id=usuario_id,
        acao=AcaoAcesso.VISUALIZACAO,
        criado_em__gte=inicio,
    ).count()
    if acessos <= settings.ALERTA_ACESSOS_LIMITE:
        return False
    # o próprio log de auditoria diz se já houve alerta nesta janela
    ja_avisado = LogAuditoria.objects.filter(
        acao=AcaoAuditoria.ALERTA_SEGURANCA,
        registro_id=str(usuario_id),
        campos_alterados__contains=[ACESSOS_EM_MASSA],
        criado_em__gte=inicio,
    ).exists()
    if ja_avisado:
        return False
    enviar_alerta(ACESSOS_EM_MASSA, usuario_id, {...})
    return True
```

</details>

<details>
<summary><b>Tela — termos de consentimento</b></summary>
<br>

![Termos de consentimento](evidencias/6-semestre/termos.png)

</details>

### 📚 9. Documentação final do projeto (AKA-104)

Escrevi a documentação de entrega do repositório principal: referência da API com todas as rotas, documento de LGPD e inventário de dados pessoais, manual de instalação, manual do usuário com prints de cada tela, documentos das sprints e a release da Sprint 3.

🔗 [PR #16 — API, LGPD, installation and user manual documentation](https://github.com/DenariusData/API-6SEM/commit/9a0ab6fc8bf7ac07aef4f4d54bdd56ab7c506796) · [Release v3.0.0](https://github.com/DenariusData/API-6SEM/commit/3fcf7976ac0eebb78b8bfb19cfa3d5a3870fe003) · Documentos: [api.md](https://github.com/DenariusData/API-6SEM/blob/main/docs/api.md) · [lgpd.md](https://github.com/DenariusData/API-6SEM/blob/main/docs/lgpd.md) · [manual-usuario.md](https://github.com/DenariusData/API-6SEM/blob/main/docs/manual-usuario.md)

---

## 📚 Aprendizados Efetivos

Foi o projeto em que tive mais responsabilidade: além de desenvolver, fui Scrum Master de um time de seis pessoas e precisei pensar o processo, não só segui-lo. Também foi meu primeiro contato com IA generativa aplicada (RAG e busca vetorial) e com a LGPD na prática. Aprendi que regras importantes de dados, como "todo documento tem uma área principal" e "o log não pode ser alterado", devem ficar **no banco**, e não só na aplicação.

### 🧠 Hard Skills

> **Escala (Taxonomia de Bloom adaptada):** ★☆☆☆ Ouvi falar (lembrar) → ★★☆☆ Entendi → ★★★☆ Sei fazer com ajuda (aplicar) → ★★★★ Sei fazer com autonomia (aplicar)

| Tecnologia / Método | Nível | Classificação | Onde apliquei |
|---------------------|:-----:|---------------|---------------|
| Modelagem relacional (PostgreSQL) | ★★★★ | Sei fazer com autonomia | Banco de documentos, taxonomia e relação N:N com área principal |
| Triggers e funções em PL/pgSQL | ★★★☆ | Sei fazer com ajuda | Área principal única e log imutável |
| LGPD aplicada a sistemas | ★★★☆ | Sei fazer com ajuda | Log imutável sem dado pessoal, consentimento, exclusão física, alertas |
| Python + Django (API REST, ORM, migrations) | ★★★☆ | Sei fazer com ajuda | Visualizador, busca, auditoria, termos, exclusão de conta |
| Busca vetorial com pgvector (HNSW) | ★★★☆ | Sei fazer com ajuda | Busca restrita a documentos disponíveis |
| RAG / LLM local com Ollama | ★★☆☆ | Entendi | Teste do bge-m3 local e ajustes nas fontes da resposta |
| Testes com pytest (integração) | ★★★☆ | Sei fazer com ajuda | Testes de log imutável, auditoria, termos, exclusão e alertas |
| Vue 3 | ★★★★ | Sei fazer com autonomia | Telas de auditoria, termos, exclusão de conta e acervo |
| GitHub Actions (CI) | ★★★☆ | Sei fazer com ajuda | Primeira versão do CI e validação do título do PR |
| Git Flow e Conventional Commits | ★★★★ | Sei fazer com autonomia | Estratégia de branch e padrão de commit do time |
| Scrum (Scrum Master) | ★★★★ | Sei fazer com autonomia | Ritos, distribuição de tarefas e relatórios semanais |
| Redes neurais (sugestão do tipo de documento) | ★☆☆☆ | Ouvi falar | Implementado por outro membro do time |

### 🤝 Soft Skills

| Competência | Situação no projeto | O que fiz |
|-------------|---------------------|-----------|
| Liderança | Como Scrum Master, o time tinha disponibilidade e níveis de experiência diferentes | Organizei o trabalho em uma tarefa por pessoa, do início ao fim, com tempo máximo por tarefa e controle das entregas em uma planilha compartilhada |
| Comunicação | Havia pouco retorno do time no grupo e o professor pediu mais funcionalidades ponta a ponta | Mantive mensagens de acompanhamento ao longo da semana, levei a situação ao professor e repriorizamos o backlog com a PO (LGPD + uma funcionalidade ponta a ponta) |
| Pensamento crítico | Ao restringir a busca da IA aos documentos aprovados, percebi que o índice HNSW do pgvector aplica o filtro só depois de buscar os vizinhos mais próximos, então a busca podia voltar com menos trechos ou vazia | Testei as alternativas antes de escolher: liguei a busca iterativa do pgvector (`relaxed_order`) e refiz a ordem pela similaridade, porque o `strict_order` também resolvia, mas ficou cerca de 10 vezes mais lento no p95 |
| Proatividade | O botão "Ver documento" das respostas da IA não tinha como abrir o visualizador, porque as fontes não traziam o id do documento | Incluí o `documento_id` nas fontes da resposta dentro da minha tarefa de busca (AKA-51), para o botão funcionar, sem precisar abrir um card novo |
| Qualidade e revisão | Os devs costumavam enviar muitas alterações de uma vez | Revisei cada PR contra os critérios de aceite do Jira, com a aprovação obrigatória configurada no GitHub antes do merge na `develop` |

---

## 🔎 Navegação entre Projetos

- [1º Semestre: Calculadora Científica](API-1-semestre.md)
- [2º Semestre: PACER+ — Avaliador de Competências](API-2-semestre.md)
- [3º Semestre: Altime — Controle de Ponto e Gestão de Funcionários](API-3-semestre.md)
- [4º Semestre: Radarius — Monitoramento e Alerta de Tráfego](API-4-semestre.md)
- [5º Semestre: Nexus — Plataforma Analítica de Dados de Projetos](API-5-semestre.md)
- **6º Semestre:** AkaVision — Classificador e Consulta Inteligente de Documentos Técnicos

[⬅️ Voltar ao Portfólio](../README.md)
