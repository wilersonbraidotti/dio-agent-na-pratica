# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

### Configure

<img width="820" height="515" alt="image" src="https://github.com/user-attachments/assets/1373728f-6e47-4019-906b-2f195161ebfe" />

### Estudar

<img width="785" height="446" alt="image" src="https://github.com/user-attachments/assets/5fc27a50-5dd6-486b-8437-be46359e033b" />

### Praticar

<img width="793" height="390" alt="image" src="https://github.com/user-attachments/assets/353f0943-f67a-40d0-a674-866796fef682" />
<img width="793" height="695" alt="image" src="https://github.com/user-attachments/assets/3055ffc8-ec3c-4efe-bb5d-6e91d7ea05ff" />


### Planejar

<img width="785" height="553" alt="image" src="https://github.com/user-attachments/assets/7f2b71a8-fac7-4d5b-94b1-837a26a124c2" />
<img width="785" height="602" alt="image" src="https://github.com/user-attachments/assets/667204b8-c743-4016-9f0f-783b9ff77a97" />
<img width="785" height="467" alt="image" src="https://github.com/user-attachments/assets/a5eb88c0-da22-47dd-a8ff-dfff2dfa0fe5" />

Segue plano solicitando formato visual
[ai-builder-visual-roadmap.html](https://github.com/user-attachments/files/36899601/ai-builder-visual-roadmap.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Carreira AI Builder — Mapa e Plano de Estudos</title>
  <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
</head>
<body class="bg-[var(--background)] text-[var(--foreground)] antialiased m-0 p-0">
  <div class="max-w-5xl mx-auto px-4 sm:px-6 py-6 sm:py-8 space-y-8 min-w-0">

    <!-- Cabeçalho -->
    <header class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 pb-5 border-b border-[var(--border)]">
      <div class="space-y-1.5 min-w-0">
        <p class="text-xs font-medium uppercase tracking-wider text-[var(--primary)]">DIO · Carreira AI Builder</p>
        <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-[var(--foreground)]">Mapa de Formações &amp; Plano de 4 Semanas</h1>
        <p class="text-sm text-[var(--muted-foreground)] max-w-2xl">
          Clique em uma Formação para ver o que você constrói em cada caminho e acompanhe o seu cronograma estimado de <strong class="text-[var(--foreground)]">1h por dia (seg–sex)</strong>.
        </p>
      </div>
      <div class="flex flex-wrap gap-2 shrink-0 text-xs">
        <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)]">
          <span class="w-2 h-2 rounded-full bg-[var(--chart-1)]"></span> Básico
        </span>
        <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)]">
          <span class="w-2 h-2 rounded-full bg-[var(--chart-2)]"></span> Intermediário
        </span>
        <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-[var(--card)] border border-[var(--border)] text-[var(--muted-foreground)]">
          <span class="w-2 h-2 rounded-full bg-[var(--chart-3)]"></span> Avançado
        </span>
      </div>
    </header>

    <!-- Seção 1: Mapa Visual da Carreira -->
    <section class="space-y-4">
      <div class="flex items-center justify-between gap-2 flex-wrap">
        <h2 class="text-lg font-semibold text-[var(--foreground)]">1. Formações da Carreira AI Builder</h2>
        <span class="text-xs text-[var(--muted-foreground)]">A base vem primeiro; depois você escolhe 1, 2 ou os 3 caminhos</span>
      </div>

      <!-- Fluxo visual: Base -> 3 caminhos -->
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-2xl p-4 sm:p-6 space-y-5">
        <!-- Nó de base -->
        <div class="flex flex-col items-center">
          <button
            type="button"
            data-track="base"
            class="track-node w-full sm:w-[26rem] text-left rounded-xl border-2 p-4 transition-all cursor-pointer bg-[var(--content)] border-[var(--primary)] shadow-sm"
          >
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <span class="text-xs font-semibold px-2 py-0.5 rounded-full bg-[var(--primary)] text-[var(--primary-foreground)]">Passo 1 · Base</span>
              <span class="inline-flex items-center gap-1.5 text-xs text-[var(--muted-foreground)]">
                <span class="w-2 h-2 rounded-full bg-[var(--chart-1)]"></span> Básico
              </span>
            </div>
            <div class="text-base font-semibold text-[var(--foreground)]">Inteligência Artificial na Prática</div>
            <p class="text-xs text-[var(--muted-foreground)] mt-1">Usar IA com método, prompt e contexto — ponto de partida para iniciantes.</p>
          </button>

          <!-- Conectores visuais desktop -->
          <div class="hidden md:flex flex-col items-center w-full mt-0" aria-hidden="true">
            <div class="w-0.5 h-5 bg-[var(--border)]"></div>
            <div class="w-2/3 h-0.5 bg-[var(--border)]"></div>
            <div class="w-2/3 flex justify-between">
              <div class="w-0.5 h-5 bg-[var(--border)]"></div>
              <div class="w-0.5 h-5 bg-[var(--border)]"></div>
              <div class="w-0.5 h-5 bg-[var(--border)]"></div>
            </div>
          </div>

          <!-- Conector simples mobile -->
          <div class="flex md:hidden flex-col items-center my-2 text-[var(--muted-foreground)]" aria-hidden="true">
            <div class="w-0.5 h-4 bg-[var(--border)]"></div>
            <span class="text-xs px-2 py-0.5 rounded-full border border-[var(--border)] bg-[var(--background)]">Depois, escolha seu caminho</span>
            <div class="w-0.5 h-4 bg-[var(--border)]"></div>
          </div>
        </div>

        <!-- 3 caminhos independentes -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 sm:gap-4">
          <button
            type="button"
            data-track="negocios"
            class="track-node text-left rounded-xl border border-[var(--card-border)] p-4 transition-all cursor-pointer bg-[var(--content)] hover:border-[var(--primary)]"
          >
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <span class="text-xs font-medium text-[var(--muted-foreground)]">Caminho A · Sem código</span>
              <span class="inline-flex items-center gap-1.5 text-xs text-[var(--muted-foreground)]">
                <span class="w-2 h-2 rounded-full bg-[var(--chart-1)]"></span> Básico
              </span>
            </div>
            <div class="text-sm font-semibold text-[var(--foreground)]">Inteligência Artificial Aplicada a Negócios</div>
            <p class="text-xs text-[var(--muted-foreground)] mt-1.5">Produto digital com Lovable + automações no n8n.</p>
          </button>

          <button
            type="button"
            data-track="saas"
            class="track-node text-left rounded-xl border border-[var(--card-border)] p-4 transition-all cursor-pointer bg-[var(--content)] hover:border-[var(--primary)]"
          >
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <span class="text-xs font-medium text-[var(--muted-foreground)]">Caminho B · Software</span>
              <span class="inline-flex items-center gap-1.5 text-xs text-[var(--muted-foreground)]">
                <span class="w-2 h-2 rounded-full bg-[var(--chart-2)]"></span> Intermediário
              </span>
            </div>
            <div class="text-sm font-semibold text-[var(--foreground)]">Desenvolvimento de SaaS com IA e Claude Code</div>
            <p class="text-xs text-[var(--muted-foreground)] mt-1.5">SaaS publicado com TypeScript, Next.js e Supabase.</p>
          </button>

          <button
            type="button"
            data-track="agentes"
            class="track-node text-left rounded-xl border border-[var(--card-border)] p-4 transition-all cursor-pointer bg-[var(--content)] hover:border-[var(--primary)]"
          >
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <span class="text-xs font-medium text-[var(--muted-foreground)]">Caminho C · Agentes</span>
              <span class="inline-flex items-center gap-1.5 text-xs text-[var(--muted-foreground)]">
                <span class="w-2 h-2 rounded-full bg-[var(--chart-3)]"></span> Avançado
              </span>
            </div>
            <div class="text-sm font-semibold text-[var(--foreground)]">Formação Avançada em Orquestração de Agentes de IA</div>
            <p class="text-xs text-[var(--muted-foreground)] mt-1.5">Time de agentes com LangChain, LangGraph e MCP.</p>
          </button>
        </div>

        <!-- Painel de detalhe da Formação selecionada -->
        <div id="track-detail" class="rounded-xl bg-[var(--background)] border border-[var(--border)] p-4 sm:p-5 grid grid-cols-1 sm:grid-cols-3 gap-4 text-sm">
          <!-- preenchido via JS -->
        </div>
      </div>
    </section>

    <!-- Seção 2: Plano de Estudos em 4 Semanas -->
    <section class="space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h2 class="text-lg font-semibold text-[var(--foreground)]">2. Plano de Estudos — 4 Semanas (Estimativa)</h2>
          <p class="text-xs text-[var(--muted-foreground)] mt-0.5">
            Baseado nos 3 módulos reais de <strong class="text-[var(--foreground)]">Inteligência Artificial na Prática</strong> · 1h/dia, segunda a sexta (5h/semana · 20h totais)
          </p>
        </div>

        <!-- Progresso geral -->
        <div class="flex items-center gap-3 bg-[var(--card)] border border-[var(--border)] rounded-xl px-3.5 py-2 shrink-0">
          <div class="w-28 h-2 rounded-full bg-[var(--content)] overflow-hidden border border-[var(--card-border)]">
            <div id="progress-bar" class="h-full bg-[var(--primary)] transition-all duration-300" style="width: 0%"></div>
          </div>
          <span id="progress-label" class="text-xs font-mono tabular-nums text-[var(--foreground)]">0/12 blocos</span>
        </div>
      </div>

      <!-- Barra visual das 4 semanas (proporção de módulos) -->
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-2xl p-4 sm:p-5 space-y-3">
        <div class="flex items-center justify-between text-xs text-[var(--muted-foreground)]">
          <span>Distribuição dos módulos ao longo das 4 semanas</span>
          <span class="font-mono tabular-nums">20h estimadas</span>
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
          <button type="button" data-week-jump="1" class="week-bar text-left rounded-lg p-2.5 border border-[var(--card-border)] bg-[var(--content)] hover:border-[var(--primary)] transition-colors cursor-pointer">
            <div class="h-2 rounded-full mb-2 bg-[var(--chart-1)]"></div>
            <div class="text-xs font-semibold text-[var(--foreground)]">Semana 1 · 5h</div>
            <div class="text-xs text-[var(--muted-foreground)] truncate">Módulo 1 · Fundamentos</div>
          </button>
          <button type="button" data-week-jump="2" class="week-bar text-left rounded-lg p-2.5 border border-[var(--card-border)] bg-[var(--content)] hover:border-[var(--primary)] transition-colors cursor-pointer">
            <div class="h-2 rounded-full mb-2 bg-[var(--chart-2)]"></div>
            <div class="text-xs font-semibold text-[var(--foreground)]">Semana 2 · 5h</div>
            <div class="text-xs text-[var(--muted-foreground)] truncate">Módulo 2 · Prompts</div>
          </button>
          <button type="button" data-week-jump="3" class="week-bar text-left rounded-lg p-2.5 border border-[var(--card-border)] bg-[var(--content)] hover:border-[var(--primary)] transition-colors cursor-pointer">
            <div class="h-2 rounded-full mb-2 bg-[var(--chart-4)]"></div>
            <div class="text-xs font-semibold text-[var(--foreground)]">Semana 3 · 5h</div>
            <div class="text-xs text-[var(--muted-foreground)] truncate">Módulo 3 · Prática</div>
          </button>
          <button type="button" data-week-jump="4" class="week-bar text-left rounded-lg p-2.5 border border-[var(--card-border)] bg-[var(--content)] hover:border-[var(--primary)] transition-colors cursor-pointer">
            <div class="h-2 rounded-full mb-2 bg-[var(--chart-3)]"></div>
            <div class="text-xs font-semibold text-[var(--foreground)]">Semana 4 · 5h</div>
            <div class="text-xs text-[var(--muted-foreground)] truncate">Módulo 3 · Entrega</div>
          </button>
        </div>
      </div>

      <!-- Grade semanal com checklist -->
      <div id="weeks-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <!-- preenchido via JS -->
      </div>
    </section>

    <!-- Rodapé e Dica Meta de Estudo -->
    <footer class="bg-[var(--card)] border border-[var(--border)] rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4 text-xs text-[var(--muted-foreground)]">
      <div class="space-y-1 max-w-2xl">
        <p class="text-[var(--foreground)] font-medium">Dica para manter a constância</p>
        <p>
          Registre essa rotina de <strong class="text-[var(--foreground)]">1h/dia (segunda a sexta)</strong> na ferramenta <strong class="text-[var(--foreground)]">Meta de Estudo</strong> da DIO para acompanhar o progresso e receber lembretes por e-mail.
        </p>
        <p>
          A carga horária distribuída acima é uma estimativa; nomes, datas e acesso às Formações podem mudar.
        </p>
      </div>
      <div class="flex flex-wrap gap-2 shrink-0">
        <a href="https://www.dio.me/#careers" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg border border-[var(--border)] bg-[var(--content)] text-[var(--link)] hover:border-[var(--primary)] transition-colors">
          Carreiras na DIO
        </a>
        <a href="https://www.dio.me/planos" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg border border-[var(--border)] bg-[var(--content)] text-[var(--link)] hover:border-[var(--primary)] transition-colors">
          Planos PRO / Global
        </a>
        <button id="reset-progress" type="button" class="px-3 py-1.5 rounded-lg border border-[var(--border)] bg-[var(--background)] text-[var(--muted-foreground)] hover:text-[var(--foreground)] transition-colors cursor-pointer">
          Zerar checklist
        </button>
      </div>
    </footer>

  </div>

  <script>
    const STORAGE_KEY = 'dio_ai_builder_plan_v1';

    const TRACKS = {
      base: {
        title: 'Inteligência Artificial na Prática',
        badge: 'Base · Básico',
        forWho: 'Qualquer pessoa, inclusive quem nunca usou IA com método.',
        builds: 'Um plano de ação com IA para um objetivo próprio, com o apoio do DIO Agent.',
        before: 'Nenhum pré-requisito técnico. É o ponto de partida recomendado.'
      },
      negocios: {
        title: 'Inteligência Artificial Aplicada a Negócios',
        badge: 'Caminho A · Básico',
        forWho: 'Quem tem uma ideia ou problema de negócio e quer resolver sem programar.',
        builds: 'Um produto digital feito com vibe coding no Lovable, conectado a automações no n8n.',
        before: 'Concluir a Formação de base. Não exige experiência com código.'
      },
      saas: {
        title: 'Desenvolvimento de SaaS com IA e Claude Code',
        badge: 'Caminho B · Intermediário',
        forWho: 'Quem trabalha ou quer trabalhar com desenvolvimento de software.',
        builds: 'Um SaaS publicado com TypeScript, Next.js e Supabase, conduzindo agentes de código a partir de uma especificação.',
        before: 'Ajuda já conhecer lógica de programação.'
      },
      agentes: {
        title: 'Formação Avançada em Orquestração de Agentes de IA',
        badge: 'Caminho C · Avançado',
        forWho: 'Quem é técnico e quer automatizar processos de negócio com agentes.',
        builds: 'Um time de agentes com LangChain, LangGraph e MCP, com supervisão humana.',
        before: 'Ajuda já saber o básico de Python.'
      }
    };

    const WEEKS = [
      {
        num: 1,
        colorVar: '--chart-1',
        moduleTitle: 'Módulo 1: Entendendo a IA Que Você Já Usa',
        hours: '5h',
        milestone: 'Explicar, sem jargão, a diferença entre chatbot, copiloto e agente.',
        blocks: [
          { id: 'w1-b1', days: 'Seg a Qua · 3h', text: 'Assistir às aulas sobre LLMs e IA generativa, anotando com suas palavras.' },
          { id: 'w1-b2', days: 'Qui · 1h', text: 'Comparar chatbot, copiloto e agente usando exemplos do seu dia a dia.' },
          { id: 'w1-b3', days: 'Sex · 1h', text: 'Revisar anotações e tirar dúvidas sobre termos que ficaram confusos.' }
        ]
      },
      {
        num: 2,
        colorVar: '--chart-2',
        moduleTitle: 'Módulo 2: Prompt e Contexto: Pedindo Bem à IA',
        hours: '5h',
        milestone: 'Ter de 2 a 3 prompts estruturados que evitam respostas genéricas.',
        blocks: [
          { id: 'w2-b1', days: 'Seg e Ter · 2h', text: 'Assistir às aulas de engenharia de prompt e instruções com contexto.' },
          { id: 'w2-b2', days: 'Qua e Qui · 2h', text: 'Reescrever pedidos vagos com objetivo, contexto e formato claro.' },
          { id: 'w2-b3', days: 'Sex · 1h', text: 'Testar versões, comparar respostas e salvar seus melhores padrões.' }
        ]
      },
      {
        num: 3,
        colorVar: '--chart-4',
        moduleTitle: 'Módulo 3: Seu Primeiro Assistente (Prática)',
        hours: '5h',
        milestone: 'Primeira versão funcional do seu assistente ou plano de ação pronta.',
        blocks: [
          { id: 'w3-b1', days: 'Seg e Ter · 2h', text: 'Aulas sobre assistentes pessoais/profissionais para estudos e produtividade.' },
          { id: 'w3-b2', days: 'Qua e Qui · 2h', text: 'Iniciar o projeto prático / plano de ação aplicando prompt e contexto.' },
          { id: 'w3-b3', days: 'Sex · 1h', text: 'Testar o que já construiu, ajustar clareza e listar o que falta fechar.' }
        ]
      },
      {
        num: 4,
        colorVar: '--chart-3',
        moduleTitle: 'Módulo 3: Entrega e Próximo Passo',
        hours: '5h',
        milestone: 'Formação concluída, projeto entregue e próxima trilha definida.',
        blocks: [
          { id: 'w4-b1', days: 'Seg e Ter · 2h', text: 'Finalizar o projeto prático e preparar a entrega no portfólio.' },
          { id: 'w4-b2', days: 'Qua · 1h', text: 'Revisar pontos com dúvida e concluir questionários pendentes.' },
          { id: 'w4-b3', days: 'Qui e Sex · 2h', text: 'Comparar os 3 caminhos seguintes da Carreira AI Builder e escolher o próximo.' }
        ]
      }
    ];

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? JSON.parse(raw) : {};
      } catch (e) {
        return {};
      }
    }

    function saveState(state) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        // ignore storage errors
      }
    }

    let checkedState = loadState();
    let selectedTrack = 'base';

    function renderTrackDetail() {
      const t = TRACKS[selectedTrack];
      const detail = document.getElementById('track-detail');
      detail.innerHTML = `
        <div class="space-y-1">
          <div class="text-xs font-medium uppercase tracking-wide text-[var(--primary)]">Para quem é</div>
          <p class="text-xs sm:text-sm text-[var(--foreground)]">${t.forWho}</p>
        </div>
        <div class="space-y-1">
          <div class="text-xs font-medium uppercase tracking-wide text-[var(--primary)]">O que você constrói</div>
          <p class="text-xs sm:text-sm text-[var(--foreground)]">${t.builds}</p>
        </div>
        <div class="space-y-1">
          <div class="text-xs font-medium uppercase tracking-wide text-[var(--primary)]">Antes de começar</div>
          <p class="text-xs sm:text-sm text-[var(--foreground)]">${t.before}</p>
        </div>
      `;

      document.querySelectorAll('.track-node').forEach(btn => {
        const isSelected = btn.getAttribute('data-track') === selectedTrack;
        btn.classList.toggle('border-2', isSelected);
        btn.classList.toggle('border-[var(--primary)]', isSelected);
        btn.classList.toggle('shadow-sm', isSelected);
        btn.classList.toggle('border', !isSelected);
        btn.classList.toggle('border-[var(--card-border)]', !isSelected);
      });
    }

    function renderWeeks() {
      const grid = document.getElementById('weeks-grid');
      grid.innerHTML = WEEKS.map(w => {
        const doneCount = w.blocks.filter(b => checkedState[b.id]).length;
        const blocksHtml = w.blocks.map(b => {
          const checked = !!checkedState[b.id];
          return `
            <label class="flex items-start gap-2.5 p-2.5 rounded-lg border transition-colors cursor-pointer ${
              checked
                ? 'bg-[var(--background)] border-[var(--success)] opacity-80'
                : 'bg-[var(--content)] border-[var(--card-border)] hover:border-[var(--primary)]'
            }">
              <input
                type="checkbox"
                data-block-id="${b.id}"
                class="mt-0.5 accent-[var(--primary)] shrink-0"
                ${checked ? 'checked' : ''}
              />
              <span class="min-w-0 space-y-0.5">
                <span class="block text-xs font-semibold text-[var(--foreground)] ${checked ? 'line-through text-[var(--muted-foreground)]' : ''}">${b.days}</span>
                <span class="block text-xs text-[var(--muted-foreground)]">${b.text}</span>
              </span>
            </label>
          `;
        }).join('');

        return `
          <article id="week-${w.num}" class="bg-[var(--card)] border border-[var(--border)] rounded-2xl p-4 sm:p-5 flex flex-col gap-3.5 transition-all">
            <div class="flex items-start justify-between gap-3">
              <div class="space-y-1 min-w-0">
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full shrink-0" style="background: var(${w.colorVar})"></span>
                  <span class="text-xs font-semibold uppercase tracking-wide text-[var(--muted-foreground)]">Semana ${w.num} · ${w.hours}</span>
                </div>
                <h3 class="text-sm sm:text-base font-semibold text-[var(--foreground)] leading-snug">${w.moduleTitle}</h3>
              </div>
              <span class="text-xs font-mono tabular-nums px-2 py-0.5 rounded-full bg-[var(--content)] border border-[var(--card-border)] text-[var(--muted-foreground)] shrink-0">
                ${doneCount}/${w.blocks.length}
              </span>
            </div>

            <div class="space-y-2">
              ${blocksHtml}
            </div>

            <div class="mt-auto pt-3 border-t border-[var(--card-border)] flex items-start gap-2 text-xs">
              <span class="font-semibold text-[var(--success)] shrink-0">Marco ${w.num}:</span>
              <span class="text-[var(--muted-foreground)]">${w.milestone}</span>
            </div>
          </article>
        `;
      }).join('');

      grid.querySelectorAll('input[type="checkbox"]').forEach(input => {
        input.addEventListener('change', (e) => {
          const id = e.target.getAttribute('data-block-id');
          checkedState[id] = e.target.checked;
          saveState(checkedState);
          updateProgress();
          renderWeeks();
        });
      });

      updateProgress();
    }

    function updateProgress() {
      const total = WEEKS.reduce((sum, w) => sum + w.blocks.length, 0);
      const done = WEEKS.reduce((sum, w) => sum + w.blocks.filter(b => checkedState[b.id]).length, 0);
      const pct = total ? Math.round((done / total) * 100) : 0;
      document.getElementById('progress-bar').style.width = `${pct}%`;
      document.getElementById('progress-label').textContent = `${done}/${total} blocos (${pct}%)`;
    }

    document.querySelectorAll('.track-node').forEach(btn => {
      btn.addEventListener('click', () => {
        selectedTrack = btn.getAttribute('data-track');
        renderTrackDetail();
      });
    });

    document.querySelectorAll('[data-week-jump]').forEach(btn => {
      btn.addEventListener('click', () => {
        const w = btn.getAttribute('data-week-jump');
        const el = document.getElementById(`week-${w}`);
        if (el) {
          el.scrollIntoView({ behavior: 'smooth', block: 'center' });
          el.classList.add('border-[var(--primary)]');
          setTimeout(() => el.classList.remove('border-[var(--primary)]'), 1200);
        }
      });
    });

    document.getElementById('reset-progress').addEventListener('click', () => {
      checkedState = {};
      saveState(checkedState);
      renderWeeks();
    });

    renderTrackDetail();
    renderWeeks();
  </script>
</body>
</html>



### Como foi para você

> Adorei trabalhar com agentes de IA. Eles vão me ajudar a estudar conceitos, praticar e destravar desafios passo a passo e também a montar um plano de estudos para a Formação que eu escolher.
