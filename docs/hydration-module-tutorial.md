# Hydration Module - Tutorial Completo

> Como funciona o sistema de acompanhamento de hidratacao do Dietitian, do banco de dados ate a interface do paciente.

---

## Indice

1. [Visao Geral](#visao-geral)
2. [Arquitetura do Sistema](#arquitetura-do-sistema)
3. [Banco de Dados (Prisma)](#banco-de-dados-prisma)
4. [API - Modulo do Paciente](#api---modulo-do-paciente)
5. [API - Modulo do Nutricionista](#api---modulo-do-nutricionista)
6. [Frontend Web](#frontend-web)
7. [Fluxos Completos](#fluxos-completos)
8. [Referencia de Endpoints](#referencia-de-endpoints)

---

## Visao Geral

O Modulo de Hidratacao permite que **nutricionistas prescrevam metas de ingestao de agua** para seus pacientes, e que **pacientes acompanhem seu consumo diario** com registros, feedbacks e visualizacoes graficas.

### O que o modulo faz

- Nutricionistas criam **prescricoes de hidratacao** com meta diaria em mL
- Pacientes tambem podem criar **auto-prescricoes** (self-prescription)
- Pacientes registram **cada copo de agua** ao longo do dia
- O sistema calcula o **progresso diario e semanal**
- Nutricionistas e pacientes trocam **feedbacks e comentarios** sobre o progresso
- Dashboard com **graficos de pizza, barras semanais e historico**

### Stack Tecnica

| Camada | Tecnologia | Repositorio |
|--------|-----------|-------------|
| Banco de Dados | PostgreSQL + Prisma ORM | `dietitian-prisma` |
| API Backend | NestJS (TypeScript) | `dietitian-api` |
| Frontend Web | React + TypeScript | `dietitian-web` |

---

## Arquitetura do Sistema

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React)                         │
│  dietitian-web/src/modules/hydration/                           │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │ hydration-  │  │ hydration-   │  │ hydration-view/        │ │
│  │ card/       │  │ form/        │  │  - pie-chart           │ │
│  │  - card     │  │  - sheet-form│  │  - weekdays-bar-chart  │ │
│  │  - meal-plan│  │  - week-days │  │  - history-dropdown    │ │
│  │    -card    │  │    -switch   │  │  - feedback            │ │
│  │             │  │  - previous  │  │  - sheet-content       │ │
│  │             │  │    -prescrip.│  │                        │ │
│  └──────┬──────┘  └──────┬───────┘  └───────────┬────────────┘ │
│         │                │                       │              │
│  ┌──────┴────────────────┴───────────────────────┴────────┐    │
│  │                    HOOKS & SERVICES                     │    │
│  │  use-get-hydration-week    hydration-prescriptions.svc  │    │
│  │  use-hydration-card-info   hydration-feedback.service   │    │
│  │  use-hydration-view-info                                │    │
│  │  use-get-prescription      use-create-prescription      │    │
│  │  use-get-prescriptions     use-get-prescriptions-summary│    │
│  │  use-read-feedback                                      │    │
│  └────────────────────────┬───────────────────────────────┘    │
│                           │ HTTP                                │
└───────────────────────────┼─────────────────────────────────────┘
                            │
┌───────────────────────────┼─────────────────────────────────────┐
│                      API (NestJS)                               │
│                           │                                     │
│  ┌────────────────────────┴───────────────────────────────┐    │
│  │                   CONTROLLERS                           │    │
│  ├─────────────────────────┬──────────────────────────────┤    │
│  │  patients.hydration     │  dietitians.patients.hydration│    │
│  │  (lado do paciente)     │  (lado do nutricionista)      │    │
│  └────────────┬────────────┴──────────────┬───────────────┘    │
│               │                            │                    │
│  ┌────────────┴────────────────────────────┴───────────────┐   │
│  │                     USE CASES                            │   │
│  │  - prescription.get      - prescription.create           │   │
│  │  - prescriptions.summary - prescriptions.summary         │   │
│  │  - register.create       - week.get                      │   │
│  │  - register.update       - feedback.read                 │   │
│  │  - register.delete       - feedback-comment.create       │   │
│  │  - feedback.create       - feedback-comment.update       │   │
│  │  - feedback.update       - feedback-comment.delete       │   │
│  │  - feedback.delete                                       │   │
│  │  - self-prescription.get                                 │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                              │                                  │
│  ┌───────────────────────────┴─────────────────────────────┐   │
│  │                   PRISMA CLIENT                          │   │
│  └──────────────────────────┬──────────────────────────────┘   │
└─────────────────────────────┼───────────────────────────────────┘
                              │
┌─────────────────────────────┼───────────────────────────────────┐
│                    BANCO DE DADOS (PostgreSQL)                   │
│                              │                                   │
│  ┌───────────────────────────┴──────────────────────────────┐   │
│  │  HydrationPrescription                                    │   │
│  │  HydrationRegister                                        │   │
│  │  HydrationFeedback + HydrationFeedbackComment             │   │
│  └───────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

---

## Banco de Dados (Prisma)

**Repositorio:** `dietitian-prisma`

### Modelos Principais

O modulo introduziu as seguintes tabelas via migration `20260304201852_add_hydration_prescription_module`:

```prisma
model HydrationPrescription {
  id            String    @id @default(uuid())
  patientId     String
  dietitianId   String?   // nullable - permite self-prescription
  goalMl        Int       // meta diaria em mililitros
  startDate     DateTime
  endDate       DateTime?
  weekDays      Int[]     // array de dias da semana (0=dom, 1=seg, ..., 6=sab)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  patient       Patient       @relation(fields: [patientId], references: [id])
  dietitian     Dietitian?    @relation(fields: [dietitianId], references: [id])
  registers     HydrationRegister[]
  feedbacks     HydrationFeedback[]
}

model HydrationRegister {
  id              String    @id @default(uuid())
  prescriptionId  String
  amountMl        Int       // quantidade registrada em mL
  registeredAt    DateTime  @default(now())
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  prescription    HydrationPrescription @relation(fields: [prescriptionId], references: [id])
}

model HydrationFeedback {
  id              String    @id @default(uuid())
  prescriptionId  String
  patientId       String
  content         String    // texto do feedback
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  prescription    HydrationPrescription @relation(fields: [prescriptionId], references: [id])
  patient         Patient               @relation(fields: [patientId], references: [id])
  comments        HydrationFeedbackComment[]
}

model HydrationFeedbackComment {
  id          String    @id @default(uuid())
  feedbackId  String
  authorId    String    // pode ser paciente ou nutricionista
  authorType  String    // "patient" | "dietitian"
  content     String
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  feedback    HydrationFeedback @relation(fields: [feedbackId], references: [id])
}
```

### Migrations

| Migration | O que faz |
|-----------|-----------|
| `20260304201852_add_hydration_prescription_module` | Cria as tabelas `HydrationPrescription`, `HydrationRegister`, `HydrationFeedback`, `HydrationFeedbackComment` com todas as relacoes |
| `20260325145941_make_hydration_dietitian_id_nullable` | Torna `dietitianId` nullable na `HydrationPrescription`, habilitando auto-prescricoes onde o paciente define sua propria meta |

### Relacionamentos

```
Patient 1 ──── * HydrationPrescription * ──── 1 Dietitian (opcional)
                        │
                        ├── * HydrationRegister
                        │
                        └── * HydrationFeedback
                                    │
                                    └── * HydrationFeedbackComment
```

---

## API - Modulo do Paciente

**Repositorio:** `dietitian-api`
**Path:** `src/modules/patients.hydration/`

Este modulo contem tudo que o **paciente** acessa diretamente. Segue o padrao NestJS com separacao clara em controllers, use-cases, DTOs e responses.

### Estrutura de Arquivos

```
src/modules/patients.hydration/
├── patients.hydration.module.ts          # Modulo NestJS principal
│
├── controllers/
│   ├── patients.hydration.prescription.get.controller.ts
│   ├── patients.hydration.prescriptions.summary.controller.ts
│   ├── patients.hydration.register.create.controller.ts
│   ├── patients.hydration.register.update.controller.ts
│   ├── patients.hydration.register.delete.controller.ts
│   ├── patients.hydration.registers.get.controller.ts
│   ├── patients.hydration.feedback.create.controller.ts
│   ├── patients.hydration.feedback.update.controller.ts
│   ├── patients.hydration.feedback-comment.create.controller.ts
│   ├── patients.hydration.feedback-comment.update.controller.ts
│   └── patients.hydration.feedback-comment.delete.controller.ts
│
├── use-cases/
│   ├── patients.hydration.prescription.get.use-case.ts
│   ├── patients.hydration.prescriptions.summary.use-case.ts
│   ├── patients.hydration.self-prescription.get.use-case.ts
│   ├── patients.hydration.register.create.use-case.ts
│   ├── patients.hydration.register.update.use-case.ts
│   ├── patients.hydration.register.delete.use-case.ts
│   ├── patients.hydration.registers.get.use-case.ts
│   ├── patients.hydration.feedback.create.use-case.ts
│   ├── patients.hydration.feedback.update.use-case.ts
│   ├── patients.hydration.feedback.delete.use-case.ts
│   ├── patients.hydration.feedback-comment.create.use-case.ts (via dietitians module)
│   └── patients.hydration.feedback-comment.delete.use-case.ts (via dietitians module)
│
├── dtos/
│   ├── patients.hydration.register.create.dto.ts
│   ├── patients.hydration.register.update.dto.ts
│   ├── patients.hydration.register.params.dto.ts
│   ├── patients.hydration.registers.query.dto.ts
│   ├── patients.hydration.self-prescription.create.dto.ts
│   ├── patients.hydration.self-prescription.update.dto.ts
│   ├── patients.hydration.feedback.create.dto.ts
│   └── patients.hydration.feedback-comment.create.dto.ts
│   └── patients.hydration.feedback-comment.params.dto.ts
│
└── responses/
    ├── patients.hydration.register.create.response.ts
    ├── patients.hydration.register.update.response.ts
    ├── patients.hydration.register.delete.response.ts
    ├── patients.hydration.registers.get.response.ts
    ├── patients.hydration.self-prescription.get.response.ts
    ├── patients.hydration.self-prescription.create.response.ts
    ├── patients.hydration.self-prescription.update.response.ts
    ├── patients.hydration.prescriptions.summary.response.ts
    ├── patients.hydration.feedback.create.response.ts
    ├── patients.hydration.feedback.update.response.ts
    ├── patients.hydration.feedback-comment.create.response.ts
    ├── patients.hydration.feedback-comment.update.response.ts
    └── patients.hydration.feedback-comment.delete.response.ts
```

### Operacoes Disponiveis (Paciente)

#### Prescricoes

| Operacao | Descricao |
|----------|-----------|
| `GET /prescription` | Busca a prescricao ativa do paciente |
| `GET /prescriptions/summary` | Resumo de todas as prescricoes (historico) |
| `GET /self-prescription` | Busca auto-prescricao do paciente |
| `POST /self-prescription` | Paciente cria sua propria meta de hidratacao |
| `PUT /self-prescription` | Paciente atualiza sua auto-prescricao |

#### Registros de Consumo

| Operacao | Descricao |
|----------|-----------|
| `GET /registers` | Lista registros de consumo (com filtros por data) |
| `POST /register` | Registra consumo de agua (ex: 250mL) |
| `PUT /register/:id` | Atualiza um registro existente |
| `DELETE /register/:id` | Remove um registro |

#### Feedbacks e Comentarios

| Operacao | Descricao |
|----------|-----------|
| `POST /feedback` | Paciente cria feedback sobre hidratacao |
| `PUT /feedback/:id` | Atualiza feedback existente |
| `DELETE /feedback/:id` | Remove feedback |
| `POST /feedback-comment` | Adiciona comentario a um feedback |
| `PUT /feedback-comment/:id` | Atualiza comentario |
| `DELETE /feedback-comment/:id` | Remove comentario |

### Padrao de Use Case

Cada operacao segue o padrao Clean Architecture:

```
Controller (recebe request)
    └── Use Case (logica de negocio)
         └── Prisma Client (acesso ao banco)
              └── Response (formata retorno)
```

**Exemplo conceitual - Registrar consumo de agua:**

```typescript
// Controller recebe o request
@Post('register')
async create(@Body() dto: RegisterCreateDto, @CurrentUser() user) {
  return this.registerCreateUseCase.execute(dto, user.patientId);
}

// Use Case executa a logica
async execute(dto: RegisterCreateDto, patientId: string) {
  // 1. Valida se existe prescricao ativa
  // 2. Cria o registro no banco
  // 3. Retorna o registro formatado
}
```

### Utils de Hidratacao

**Path:** `src/utils/hydration/hydration.utils.ts`

Funcoes utilitarias compartilhadas entre os modulos, como:
- Calculo de progresso diario (totalMl / goalMl * 100)
- Agrupamento de registros por dia da semana
- Validacao de dias da semana ativos na prescricao

---

## API - Modulo do Nutricionista

**Repositorio:** `dietitian-api`
**Path:** `src/modules/dietitians.patients.hydration/`

Este modulo contem o que o **nutricionista** acessa para gerenciar a hidratacao dos seus pacientes.

### Estrutura de Arquivos

```
src/modules/dietitians.patients.hydration/
├── controllers/
│   ├── dietitians.patients.hydration.prescription.get.controller.ts
│   ├── dietitians.patients.hydration.prescriptions.summary.controller.ts
│   ├── dietitians.patients.hydration.feedback.read.controller.ts
│   └── dietitians.patients.hydration.feedback-comment.update.controller.ts
│
├── use-cases/
│   ├── dietitians.patients.hydration.prescription.get.use-case.ts
│   ├── dietitians.patients.hydration.prescription.create.use-case.ts
│   ├── dietitians.patients.hydration.week.get.use-case.ts
│   ├── dietitians.patients.hydration.feedback.read.use-case.ts
│   ├── dietitians.patients.hydration.feedback-comment.create.use-case.ts
│   ├── dietitians.patients.hydration.feedback-comment.delete.use-case.ts
│   └── (feedback-comment.update via shared use-case)
│
├── dtos/
│   ├── dietitians.patients.hydration.output.dto.ts
│   ├── dietitians.patients.hydration.prescription.params.dto.ts
│   ├── dietitians.patients.hydration.prescription.create.dto.ts
│   ├── dietitians.patients.hydration.feedback-comment.params.dto.ts
│   └── dietitians.patients.hydration.feedback-comment.update.dto.ts
│
└── responses/
    ├── dietitians.patients.hydration.prescriptions.summary.response.ts
    ├── dietitians.patients.hydration.feedback.read.response.ts
    ├── dietitians.patients.hydration.feedback-comment.update.response.ts
    └── dietitians.patients.hydration.feedback-comment.delete.response.ts
```

### Operacoes Disponiveis (Nutricionista)

| Operacao | Descricao |
|----------|-----------|
| `POST /prescription` | Cria prescricao de hidratacao para um paciente |
| `GET /prescription/:patientId` | Busca prescricao ativa de um paciente |
| `GET /prescriptions/summary/:patientId` | Resumo historico de prescricoes |
| `GET /week/:patientId` | Dados da semana de hidratacao do paciente |
| `GET /feedback/:patientId` | Le feedbacks do paciente |
| `POST /feedback-comment` | Comenta em um feedback do paciente |
| `PUT /feedback-comment/:id` | Atualiza comentario |
| `DELETE /feedback-comment/:id` | Remove comentario |

---

## Frontend Web

**Repositorio:** `dietitian-web`
**Path:** `src/modules/hydration/`

O frontend e organizado em componentes React com hooks customizados para data fetching e logica de estado.

### Estrutura de Arquivos

```
src/modules/hydration/
├── components/
│   ├── hydration-card/
│   │   ├── hydration-card.tsx              # Card principal do modulo
│   │   └── hydration-meal-plan-card.tsx    # Card dentro do plano alimentar
│   │
│   ├── hydration-form/
│   │   ├── hydration-sheet-form.tsx        # Formulario em sheet/modal
│   │   ├── hydration-week-days-switch.tsx  # Toggle de dias da semana
│   │   └── hydration-previous-prescriptions-dropdown.tsx
│   │
│   └── hydration-view/
│       ├── hydration-pie-chart.tsx         # Grafico de pizza (progresso diario)
│       ├── hydration-weekdays-bar-chart.tsx # Barras por dia da semana
│       ├── hydration-hystory-dropdown.tsx  # Dropdown de historico
│       ├── hydration-feedback.tsx          # Componente de feedback
│       └── hydration-sheet-content.tsx     # Conteudo do sheet/modal
│
├── hooks/
│   ├── use-get-hydration-week.ts          # Busca dados da semana
│   ├── use-hydration-card-info.ts         # Logica do card principal
│   ├── use-hydration-view-info.ts         # Logica da view detalhada
│   ├── use-get-prescription.ts            # Busca prescricao ativa
│   ├── use-get-prescriptions.ts           # Lista todas prescricoes
│   ├── use-get-prescriptions-summary.ts   # Resumo de prescricoes
│   ├── use-create-prescription.ts         # Mutacao para criar prescricao
│   └── use-read-feedback.ts               # Busca feedbacks
│
├── services/
│   ├── hydration-prescriptions.service.ts # Chamadas HTTP de prescricoes
│   └── hydration-feedback.service.ts      # Chamadas HTTP de feedbacks
│
├── dtos/
│   ├── hydration-post.dto.ts              # DTO para criar prescricao
│   ├── hydration-get-dto.ts               # DTO de resposta
│   └── hydration-week.dto.ts              # DTO de dados semanais
│
├── mocks/
│   └── hydration-week.mock.ts             # Mock para desenvolvimento/testes
│
├── factories/
│   └── format-dto-to-form.ts              # Converte DTO para formato de form
│
└── utils/
    └── deduplicate-prescriptions-by-start-date.ts  # Remove prescricoes duplicadas
```

### Componentes Principais

#### `hydration-card.tsx` - Card Principal

O ponto de entrada visual do modulo. Exibe:
- Meta diaria atual (ex: "2000 mL")
- Progresso do dia (ex: "1250 / 2000 mL")
- Indicador visual de porcentagem
- Botao para abrir a view detalhada

#### `hydration-pie-chart.tsx` - Grafico de Pizza

Mostra o progresso diario como grafico de pizza:
- **Preenchido:** quantidade ja consumida
- **Vazio:** quantidade restante ate a meta
- Porcentagem no centro

#### `hydration-weekdays-bar-chart.tsx` - Barras Semanais

Grafico de barras mostrando o consumo de cada dia da semana:
- Uma barra por dia (Seg a Dom)
- Linha horizontal indicando a meta
- Cores diferentes para dias acima/abaixo da meta

#### `hydration-sheet-form.tsx` - Formulario

Sheet/modal para criar ou editar prescricoes:
- Campo de meta em mL
- Seletor de dias da semana (`hydration-week-days-switch`)
- Dropdown de prescricoes anteriores para reutilizar
- Data de inicio e fim

#### `hydration-feedback.tsx` - Feedback

Componente para troca de feedbacks:
- Paciente escreve feedback sobre como esta indo
- Nutricionista pode comentar
- Thread de comentarios por feedback

### Hooks Principais

#### `use-get-hydration-week`

```typescript
// Busca os dados de hidratacao da semana atual
// Retorna: registros agrupados por dia, meta, progresso
const { data, isLoading } = useGetHydrationWeek(patientId);
```

#### `use-hydration-card-info`

```typescript
// Deriva informacoes para o card a partir dos dados semanais
// Retorna: goalMl, currentMl, percentage, isOnTrack
const cardInfo = useHydrationCardInfo(weekData);
```

#### `use-create-prescription`

```typescript
// Mutacao para criar nova prescricao (self-prescription)
const { mutate } = useCreatePrescription();
mutate({ goalMl: 2000, weekDays: [1,2,3,4,5], startDate: new Date() });
```

### Services

Os services sao a camada de comunicacao HTTP com a API:

#### `hydration-prescriptions.service.ts`

```typescript
// Exemplos de chamadas
getPrescription(patientId)           // GET
getPrescriptions(patientId)          // GET lista
getPrescriptionsSummary(patientId)   // GET resumo
createPrescription(dto)              // POST
```

#### `hydration-feedback.service.ts`

```typescript
// Exemplos de chamadas
readFeedback(patientId)              // GET
createFeedback(dto)                  // POST
updateFeedback(id, dto)              // PUT
```

---

## Fluxos Completos

### Fluxo 1: Nutricionista Prescreve Hidratacao

```
1. Nutricionista abre o perfil do paciente no dietitian-web
2. Clica em "Prescrever Hidratacao"
3. Preenche o formulario (hydration-sheet-form):
   - Meta: 2500 mL/dia
   - Dias: Seg a Sex
   - Data inicio: hoje
4. Frontend chama POST /dietitians/patients/hydration/prescription
5. API cria HydrationPrescription com dietitianId preenchido
6. Paciente ve a nova prescricao no seu dashboard
```

### Fluxo 2: Paciente Cria Auto-Prescricao

```
1. Paciente abre o modulo de hidratacao
2. Nao tem prescricao ativa -> ve opcao de criar propria meta
3. Define meta de 2000 mL, todos os dias
4. Frontend chama POST /patients/hydration/self-prescription
5. API cria HydrationPrescription com dietitianId = null
6. Card de hidratacao agora mostra a meta
```

### Fluxo 3: Paciente Registra Consumo

```
1. Paciente bebe um copo de agua (250mL)
2. Abre o app/web -> modulo de hidratacao
3. Clica em "Registrar" -> informa 250 mL
4. Frontend chama POST /patients/hydration/register
   Body: { amountMl: 250, prescriptionId: "..." }
5. API cria HydrationRegister
6. Pie chart atualiza: 250/2000 mL (12.5%)
7. Barra do dia no weekdays chart cresce
```

### Fluxo 4: Acompanhamento Semanal

```
1. Hook use-get-hydration-week busca dados da semana
2. Retorna array com 7 dias, cada um contendo:
   - Data
   - Lista de registros
   - Total em mL
   - Meta do dia
   - Status (atingiu/nao atingiu)
3. hydration-weekdays-bar-chart renderiza as barras
4. hydration-pie-chart mostra o progresso de hoje
5. hydration-hystory-dropdown permite ver semanas anteriores
```

### Fluxo 5: Feedback entre Paciente e Nutricionista

```
1. Paciente cria feedback: "Estou conseguindo beber mais agua!"
2. POST /patients/hydration/feedback
3. Nutricionista ve o feedback no painel
4. GET /dietitians/patients/hydration/feedback/:patientId
5. Nutricionista comenta: "Otimo progresso! Vamos aumentar a meta?"
6. POST /dietitians/patients/hydration/feedback-comment
7. Paciente ve o comentario -> conversa continua
```

---

## Referencia de Endpoints

### Paciente (`/patients/hydration`)

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| `GET` | `/prescription` | Prescricao ativa |
| `GET` | `/prescriptions/summary` | Historico de prescricoes |
| `GET` | `/self-prescription` | Auto-prescricao ativa |
| `POST` | `/self-prescription` | Criar auto-prescricao |
| `PUT` | `/self-prescription` | Atualizar auto-prescricao |
| `GET` | `/registers` | Listar registros (query: data) |
| `POST` | `/register` | Criar registro de consumo |
| `PUT` | `/register/:id` | Atualizar registro |
| `DELETE` | `/register/:id` | Remover registro |
| `POST` | `/feedback` | Criar feedback |
| `PUT` | `/feedback/:id` | Atualizar feedback |
| `DELETE` | `/feedback/:id` | Remover feedback |
| `POST` | `/feedback-comment` | Criar comentario |
| `PUT` | `/feedback-comment/:id` | Atualizar comentario |
| `DELETE` | `/feedback-comment/:id` | Remover comentario |

### Nutricionista (`/dietitians/patients/hydration`)

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| `POST` | `/prescription` | Criar prescricao para paciente |
| `GET` | `/prescription/:patientId` | Prescricao ativa do paciente |
| `GET` | `/prescriptions/summary/:patientId` | Historico do paciente |
| `GET` | `/week/:patientId` | Dados semanais do paciente |
| `GET` | `/feedback/:patientId` | Feedbacks do paciente |
| `POST` | `/feedback-comment` | Comentar em feedback |
| `PUT` | `/feedback-comment/:id` | Atualizar comentario |
| `DELETE` | `/feedback-comment/:id` | Remover comentario |

---

## Resumo da Arquitetura

O modulo de hidratacao segue principios solidos de engenharia de software:

- **Clean Architecture** - Separacao clara entre controllers, use-cases e data access
- **CQRS-like** - Cada operacao tem seu proprio controller, use-case, DTO e response
- **Modularidade** - Modulo do paciente e do nutricionista sao independentes
- **Type Safety** - DTOs tipados em toda a stack (Prisma -> API -> Frontend)
- **Component-Based UI** - Componentes React isolados e reutilizaveis
- **Custom Hooks** - Logica de estado e data fetching desacoplada dos componentes
- **Service Layer** - Camada de servicos no frontend para chamadas HTTP

> Construido com TypeScript de ponta a ponta, do schema Prisma ate os componentes React.
