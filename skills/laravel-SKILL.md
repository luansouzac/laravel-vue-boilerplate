# Skill: Laravel — Vallore Gestões

## Quando esta skill ativa
Sempre que estiver trabalhando em qualquer arquivo PHP do projeto: controllers, models, services, migrations, requests, resources, policies, testes ou configuração do Laravel.

---

## Stack e Versões

- PHP 8.2+ com strict_types em todos os arquivos
- Laravel 11
- MySQL com arquitetura Multi-tenant
- Autenticação via Laravel Sanctum (stateless, tokens de API)
- Testes com **Pest** (nunca PHPUnit diretamente)

---

## Regra Absoluta — Multi-tenant

> Esta é a regra mais crítica do projeto. Nunca esqueça.

**Todo Model que pertence a um tenant DEVE ter um Global Scope de tenant.**

```php
// app/Models/Scopes/TenantScope.php
class TenantScope implements Scope
{
    public function apply(Builder $builder, Model $model): void
    {
        $builder->where('tenant_id', auth()->user()?->tenant_id);
    }
}

// Em cada Model tenant-aware:
protected static function booted(): void
{
    static::addGlobalScope(new TenantScope());
}
```

- Nunca escreva uma query sem scope de tenant.
- Toda requisição autenticada passa pelo middleware `EnsureTenantContext`.
- O Master (Vallore) é o único perfil que pode usar `withoutGlobalScope(TenantScope::class)`.

---

## Hierarquia de Perfis

| Perfil | Constante | Escopo |
|---|---|---|
| Master | `Role::MASTER` | Global — todas as empresas |
| ADM do Cliente | `Role::TENANT_ADMIN` | Apenas seu tenant |
| Colaborador | `Role::COLLABORATOR` | Módulos liberados pelo ADM |

Verificações de permissão **sempre** via Policy ou Gate — nunca inline no controller:

```php
// ✅ Correto
$this->authorize('update', $process);

// ❌ Proibido
if ($user->role !== 'admin') abort(403);
```

---

## Arquitetura de Camadas

### Controller → Service → Model

Controllers são finos: recebem a request, delegam para o Service, retornam o Resource.

```
app/
├── Http/
│   ├── Controllers/        # Finos — só orquestram
│   ├── Requests/           # Validação — sempre Form Request
│   └── Resources/          # Formatação JSON — sempre API Resource
├── Services/               # Lógica de negócio
├── Models/                 # Eloquent + Global Scopes
└── Policies/               # Autorização granular
```

### Exemplo de fluxo completo

```php
// Controller
class ProcessController extends Controller
{
    public function __construct(private ProcessService $service) {}

    public function store(StoreProcessRequest $request): ProcessResource
    {
        $this->authorize('create', Process::class);
        $process = $this->service->create($request->validated());
        return new ProcessResource($process);
    }
}

// Service
class ProcessService
{
    public function create(array $data): Process
    {
        return Process::create([
            ...$data,
            'tenant_id' => auth()->user()->tenant_id,
        ]);
    }
}

// Form Request
class StoreProcessRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name'        => ['required', 'string', 'max:255'],
            'description' => ['nullable', 'string'],
        ];
    }
}

// API Resource
class ProcessResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'          => $this->id,
            'name'        => $this->name,
            'description' => $this->description,
            'created_at'  => $this->created_at->toISOString(),
        ];
    }
}
```

---

## Migrations

- Sempre reversíveis (`down()` implementado).
- Toda tabela tenant-aware deve ter `tenant_id` com foreign key.
- Usar `foreignId()->constrained()->cascadeOnDelete()`.

```php
Schema::create('processes', function (Blueprint $table) {
    $table->id();
    $table->foreignId('tenant_id')->constrained()->cascadeOnDelete();
    $table->string('name');
    $table->text('description')->nullable();
    $table->timestamps();
    $table->softDeletes();
});
```

---

## Autenticação e Segurança

- Sanctum para tokens de API (stateless).
- Rate limiting em todas as rotas da API via `throttle`.
- Nunca armazenar senhas ou tokens de terceiros em texto plano.
- Nunca usar `DB::statement` raw sem comentário explicativo.
- Toda rota da API deve estar dentro do grupo `auth:sanctum`.

```php
Route::middleware(['auth:sanctum', 'tenant'])->group(function () {
    // rotas protegidas
});
```

---

## Armazenamento de Arquivos

**Sempre usar a abstração do Laravel Filesystem** — nunca o filesystem diretamente:

```php
// ✅ Correto — troca de driver é só config
Storage::disk('documents')->put($path, $file);
Storage::disk('documents')->url($path);

// ❌ Proibido — acopla ao disco local
file_put_contents('/storage/app/' . $path, $file);
```

O driver começa como `local` e migra para Cloudflare R2 (S3-compatible) sem refatoração de código.

**PROIBIDO:** qualquer integração com MEGA.nz.

---

## Busca Inteligente por Tags

```php
// Tabela pivot: taggables (polimórfica)
// Ao buscar por tag, sugere documentos e processos relacionados
$related = Document::whereHas('tags', fn($q) =>
    $q->whereIn('slug', $tagSlugs)
)->get();
```

---

## Testes com Pest

- Sempre escrever testes para Services e endpoints críticos.
- Usar `RefreshDatabase` em testes de integração.
- Isolar tenant nos testes com factory de tenant.

```php
it('collaborator cannot access other tenant processes', function () {
    $tenant1 = Tenant::factory()->create();
    $tenant2 = Tenant::factory()->create();

    $user = User::factory()->for($tenant1)->collaborator()->create();
    $process = Process::factory()->for($tenant2)->create();

    actingAs($user)
        ->getJson("/api/processes/{$process->id}")
        ->assertForbidden();
});
```

---

## O que NUNCA fazer

- ❌ Query sem scope de tenant
- ❌ Lógica de negócio no Controller
- ❌ Checagem de permissão inline (fora de Policy/Gate)
- ❌ `DB::statement` raw sem justificativa
- ❌ Integração com MEGA.nz
- ❌ Armazenamento de arquivo sem `Storage::disk()`
- ❌ Commit sem aprovação explícita do responsável
- ❌ Hardcode de configuração — sempre `.env`
- ❌ Migration sem `down()` implementado