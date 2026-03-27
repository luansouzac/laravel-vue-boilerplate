# Skill: Segurança — Vallore Gestões

## Quando esta skill ativa
Sempre que estiver escrevendo código novo, revisando código existente, configurando infraestrutura, adicionando dependências ou tomando qualquer decisão arquitetural. Segurança não é uma etapa final — é verificada em cada linha.

---

## Princípio Central

> **Security by default.** A opção mais segura deve ser o caminho padrão, não a exceção. Se precisar justificar por que algo é seguro, provavelmente não é.

---

## 1. OWASP Top 10 — Aplicado ao Projeto

### A01 — Broken Access Control (Risco #1 mundial)

O maior risco do Vallore por ser multi-tenant. Um tenant acessando dados de outro é uma falha crítica.

```php
// ❌ NUNCA — query sem isolamento de tenant
$processes = Process::all();
$process = Process::find($id);

// ✅ SEMPRE — Global Scope garante isolamento automático
// (TenantScope aplicado no Model — ver laravel-SKILL.md)
$processes = Process::all();         // já filtrado pelo scope
$process = Process::findOrFail($id); // 404 automático se não pertencer ao tenant

// ✅ Para o Master (único que pode ver tudo):
$processes = Process::withoutGlobalScope(TenantScope::class)->all();
```

**Teste obrigatório para cada recurso novo:**
```php
it('tenant A cannot access tenant B resources', function () {
    [$tenantA, $tenantB] = [Tenant::factory()->create(), Tenant::factory()->create()];
    $user  = User::factory()->for($tenantA)->create();
    $model = Model::factory()->for($tenantB)->create();

    actingAs($user)
        ->getJson("/api/resource/{$model->id}")
        ->assertNotFound(); // 404, não 403 — não revela que o recurso existe
});
```

### A02 — Cryptographic Failures

```php
// ❌ NUNCA
User::create(['password' => $request->password]);
$token = $apiKey; // token em texto plano

// ✅ SEMPRE
User::create(['password' => Hash::make($request->password)]);
$token = Crypt::encryptString($apiKey); // tokens sensíveis criptografados

// ✅ Campos sensíveis com cast automático no Model
protected $casts = [
    'password'    => 'hashed',
    'secret_key'  => 'encrypted', // Laravel 9+ cast nativo
];

// ❌ NUNCA armazenar no banco
// - Senhas de serviços de terceiros
// - Tokens OAuth de terceiros em texto plano
// - Chaves de API externas sem criptografia
```

### A03 — Injection (SQL, XSS)

**SQL Injection — Laravel:**
```php
// ❌ NUNCA — concatenação de string em query
DB::select("SELECT * FROM users WHERE email = '$email'");

// ✅ SEMPRE — Eloquent ou bindings
User::where('email', $email)->first();
DB::table('users')->where('email', $email)->first();

// ✅ Se precisar de raw SQL (raro), sempre com bindings
DB::select('SELECT * FROM users WHERE email = ?', [$email]);
```

**Mass Assignment — proteger sempre:**
```php
// ❌ NUNCA
$model->fill($request->all());

// ✅ SEMPRE — $fillable explícito
protected $fillable = ['name', 'description']; // lista branca
// ou
$model->fill($request->only(['name', 'description']));
```

**XSS — Vue.js:**
```vue
<!-- ❌ NUNCA renderizar HTML do usuário sem sanitização -->
<div v-html="userInput"></div>

<!-- ✅ SEMPRE — interpolação segura (escapa automaticamente) -->
<div>{{ userInput }}</div>

<!-- ✅ Se v-html for inevitável, sanitize antes -->
<div v-html="sanitized(userInput)"></div>
```

```ts
// composables/useSanitize.ts
import DOMPurify from 'dompurify'

export function useSanitize() {
  const sanitize = (html: string): string =>
    DOMPurify.sanitize(html, { ALLOWED_TAGS: ['b', 'i', 'em', 'strong'] })
  return { sanitize }
}
```

### A04 — Insecure Design (Multi-tenant)

- Nunca confiar no `tenant_id` vindo do request. Sempre pegar do usuário autenticado.
- Nunca expor IDs sequenciais — use UUIDs para recursos sensíveis.

```php
// ❌ NUNCA — tenant_id do request é manipulável
$data['tenant_id'] = $request->tenant_id;

// ✅ SEMPRE — tenant_id do usuário autenticado
$data['tenant_id'] = auth()->user()->tenant_id;

// ✅ UUIDs para recursos expostos na URL
$table->uuid('id')->primary(); // em vez de $table->id()
```

### A05 — Security Misconfiguration

**Laravel — checklist obrigatório antes do deploy:**
```bash
# Garantir que estas variáveis estão corretas em produção
APP_ENV=production
APP_DEBUG=false          # CRÍTICO: debug=true em prod vaza stack traces
APP_KEY=                 # deve estar gerado

# Executar após deploy
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
```

**Headers de segurança no Nginx:**
```nginx
# Adicionar ao bloco server em docker/nginx/frontend.conf
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self';" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

### A06 — Vulnerable Components

```bash
# Backend — rodar antes de todo commit e no CI
composer audit

# Frontend — rodar antes de todo commit e no CI
pnpm audit

# Atualizar dependências com segurança
composer update --with-all-dependencies
pnpm update
```

**Regra:** nunca ignorar avisos de `audit` sem investigar primeiro.

### A07 — Authentication Failures

```php
// Rate limiting em rotas de autenticação — obrigatório
Route::middleware('throttle:5,1')->group(function () {
    Route::post('/login', [AuthController::class, 'login']);
    Route::post('/password/reset', [PasswordController::class, 'reset']);
});

// Session config — config/session.php
'lifetime'  => 120,      // 2 horas (não mais)
'secure'    => true,     // apenas HTTPS
'http_only' => true,     // não acessível via JS
'same_site' => 'lax',    // proteção CSRF
```

```ts
// Vue — token no header Authorization, nunca em cookie manual
// composables/useApi.ts
axios.defaults.headers.common['Authorization'] = `Bearer ${token}`
// ❌ NUNCA armazenar token sensível em localStorage sem necessidade
// ✅ Pinia store em memória + refresh automático
```

### A08 — Software and Data Integrity

```php
// Validar MIME type real do arquivo, não só a extensão
$request->validate([
    'file' => [
        'required',
        'file',
        'max:10240', // 10MB
        function ($attribute, $value, $fail) {
            $mime = mime_content_type($value->getRealPath());
            $allowed = ['application/pdf', 'image/jpeg', 'image/png', 'image/webp'];
            if (!in_array($mime, $allowed)) {
                $fail('Tipo de arquivo não permitido.');
            }
        },
    ],
]);

// Nunca executar arquivos enviados pelo usuário
// Storage::disk() isola os arquivos fora do webroot automaticamente
```

### A09 — Logging and Monitoring

```php
// Logar eventos críticos de segurança
Log::channel('security')->warning('Failed login attempt', [
    'email'      => $request->email,
    'ip'         => $request->ip(),
    'user_agent' => $request->userAgent(),
]);

Log::channel('security')->info('Tenant data access', [
    'user_id'    => auth()->id(),
    'tenant_id'  => auth()->user()->tenant_id,
    'resource'   => $resource,
    'action'     => 'read',
]);
```

**Nunca logar:**
- Senhas (mesmo com erro de validação)
- Tokens de sessão
- Dados pessoais completos (CPF, cartão, etc.)

### A10 — SSRF (Server-Side Request Forgery)

```php
// Se precisar fazer requisições externas, validar a URL
$allowedDomains = ['api.parceiro.com.br'];
$host = parse_url($url, PHP_URL_HOST);

if (!in_array($host, $allowedDomains)) {
    abort(422, 'URL não permitida.');
}
```

---

## 2. Segurança Multi-tenant — Checklist por Feature

Antes de entregar qualquer feature nova, verificar:

- [ ] O Model tem `TenantScope` aplicado?
- [ ] Existe teste que tenta acessar recurso de outro tenant?
- [ ] O `tenant_id` vem de `auth()->user()->tenant_id` (nunca do request)?
- [ ] A Policy foi criada e está sendo chamada no Controller?
- [ ] O recurso usa UUID em vez de ID sequencial na URL?
- [ ] Campos sensíveis estão usando cast `encrypted` ou `hashed`?
- [ ] Upload de arquivo valida MIME type real?
- [ ] Rate limiting aplicado em rotas de escrita?

---

## 3. Ferramentas de Análise Estática

### Backend — Larastan (PHPStan para Laravel)

```bash
# Instalação
composer require --dev larastan/larastan

# Configuração mínima — phpstan.neon na raiz do backend
includes:
  - vendor/larastan/larastan/extension.neon

parameters:
  paths:
    - app
    - database
  level: 5   # aumentar para 8 quando o projeto estiver maduro
```

```bash
# Rodar análise
./vendor/bin/phpstan analyse

# Rodar no CI — falha o build se encontrar erros
./vendor/bin/phpstan analyse --error-format=github
```

### Backend — Laravel Pint (formatação + qualidade)

```bash
# Instalação (já vem com Laravel 11)
./vendor/bin/pint

# Verificar sem corrigir (para CI)
./vendor/bin/pint --test
```

### Frontend — ESLint com regras de segurança

```bash
pnpm add -D eslint @vue/eslint-config-typescript eslint-plugin-vue
```

```js
// .eslintrc.cjs
module.exports = {
  extends: [
    'plugin:vue/vue3-strongly-recommended',
    '@vue/eslint-config-typescript',
  ],
  rules: {
    'vue/no-v-html': 'error',          // proíbe v-html sem justificativa
    'no-eval': 'error',                // proíbe eval()
    'no-implied-eval': 'error',
  },
}
```

### Frontend — auditoria de dependências

```bash
# Verificar vulnerabilidades
pnpm audit

# Verificar versões desatualizadas
pnpm outdated
```

---

## 4. Segurança no Docker

### Dockerfile — boas práticas obrigatórias

```dockerfile
# ✅ Usar imagens Alpine (menor superfície de ataque)
FROM php:8.2-fpm-alpine

# ✅ Nunca rodar como root em produção
RUN addgroup -g 1001 appgroup && adduser -u 1001 -G appgroup -s /bin/sh -D appuser
USER appuser

# ✅ Copiar apenas o necessário — nunca copiar .env
COPY --chown=appuser:appgroup . .

# ✅ Filesystem read-only onde possível (adicionar no compose)
# read_only: true
# tmpfs:
#   - /tmp
```

```yaml
# docker-compose.yml — segurança adicional em produção
services:
  backend:
    read_only: true           # filesystem somente leitura
    tmpfs:
      - /tmp                  # apenas /tmp gravável
    cap_drop:
      - ALL                   # remove todas as capabilities Linux
    cap_add:
      - NET_BIND_SERVICE      # adiciona só o necessário
    security_opt:
      - no-new-privileges:true # impede escalada de privilégios
```

### Secrets — nunca no Dockerfile ou docker-compose

```yaml
# ❌ NUNCA
environment:
  DB_PASSWORD: minha_senha_real

# ✅ SEMPRE via .env (nunca commitado) ou Docker Secrets
environment:
  DB_PASSWORD: ${DB_PASSWORD}  # lido do .env local (não commitado)
```

**O `.env` real nunca entra no repositório. O `.env.example` sim (com valores fictícios).**

---

## 5. Segurança na VPS

### Checklist de hardening pós-deploy

```bash
# 1. Atualizar sistema
apt update && apt upgrade -y

# 2. Configurar UFW (firewall)
ufw default deny incoming
ufw default allow outgoing
ufw allow ssh
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable

# 3. Desabilitar login root via SSH
sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart sshd

# 4. Fail2ban — bloqueia IPs com tentativas de brute force
apt install fail2ban -y
systemctl enable fail2ban

# 5. Banco de dados — NUNCA expor porta externamente em produção
# (já configurado no docker-compose.prod.yml — sem ports no serviço db)
```

---

## 6. Testes de Segurança Automatizados (Pest)

### Estrutura recomendada

```
tests/
├── Feature/
│   └── Security/
│       ├── TenantIsolationTest.php    # A01 — isolamento entre tenants
│       ├── AuthorizationTest.php      # A01 — controle de acesso por perfil
│       ├── RateLimitingTest.php       # A07 — limites de requisição
│       ├── FileUploadTest.php         # A08 — validação de upload
│       └── SqlInjectionTest.php       # A03 — resistência a injeção
```

### Templates de testes de segurança

```php
// TenantIsolationTest.php
describe('Tenant Isolation', function () {

    it('returns 404 when accessing another tenant resource', function () {
        [$tenantA, $tenantB] = [Tenant::factory()->create(), Tenant::factory()->create()];
        $user     = User::factory()->for($tenantA)->collaborator()->create();
        $resource = Resource::factory()->for($tenantB)->create();

        actingAs($user)
            ->getJson("/api/resources/{$resource->id}")
            ->assertNotFound();  // 404 não revela existência do recurso
    });

    it('collaborator cannot create resources for another tenant', function () {
        [$tenantA, $tenantB] = [Tenant::factory()->create(), Tenant::factory()->create()];
        $user = User::factory()->for($tenantA)->collaborator()->create();

        actingAs($user)
            ->postJson('/api/resources', ['tenant_id' => $tenantB->id, 'name' => 'hack'])
            ->assertForbidden();
    });

    it('master can access all tenants', function () {
        $master   = User::factory()->master()->create();
        $resource = Resource::factory()->for(Tenant::factory()->create())->create();

        actingAs($master)
            ->getJson("/api/resources/{$resource->id}")
            ->assertOk();
    });

});

// AuthorizationTest.php
describe('Authorization by Role', function () {

    it('collaborator cannot access admin-only endpoints', function () {
        $user = User::factory()->collaborator()->create();

        actingAs($user)
            ->getJson('/api/admin/users')
            ->assertForbidden();
    });

    it('unauthenticated user cannot access protected routes', function () {
        $this->getJson('/api/processes')->assertUnauthorized();
        $this->postJson('/api/processes', [])->assertUnauthorized();
    });

});

// RateLimitingTest.php
describe('Rate Limiting', function () {

    it('blocks login after 5 failed attempts', function () {
        $user = User::factory()->create();

        foreach (range(1, 5) as $attempt) {
            $this->postJson('/api/login', [
                'email'    => $user->email,
                'password' => 'wrong-password',
            ]);
        }

        $this->postJson('/api/login', [
            'email'    => $user->email,
            'password' => 'wrong-password',
        ])->assertStatus(429); // Too Many Requests
    });

});

// FileUploadTest.php
describe('File Upload Security', function () {

    it('rejects executable files', function () {
        $file = UploadedFile::fake()->create('malware.php', 100, 'application/x-php');
        $user = User::factory()->create();

        actingAs($user)
            ->postJson('/api/documents', ['file' => $file])
            ->assertUnprocessable();
    });

    it('rejects files disguised with safe extension', function () {
        // Arquivo .pdf mas com conteúdo PHP
        $file = UploadedFile::fake()->createWithContent(
            'document.pdf',
            '<?php system($_GET["cmd"]); ?>'
        );
        $user = User::factory()->create();

        actingAs($user)
            ->postJson('/api/documents', ['file' => $file])
            ->assertUnprocessable();
    });

});
```

---

## 7. Pipeline de Segurança (CI)

Toda PR deve passar por estas verificações antes do merge:

```yaml
# .github/workflows/security.yml
name: Security Checks

on: [pull_request]

jobs:
  backend-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: PHP Static Analysis (Larastan)
        run: ./vendor/bin/phpstan analyse --error-format=github
      - name: Dependency Audit
        run: composer audit
      - name: Code Style
        run: ./vendor/bin/pint --test
      - name: Security Tests (Pest)
        run: ./vendor/bin/pest --group=security

  frontend-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Dependency Audit
        run: pnpm audit --audit-level=high
      - name: ESLint Security Rules
        run: pnpm lint
```

---

## 8. O que NUNCA fazer

- ❌ `APP_DEBUG=true` em produção — vaza stack traces com dados sensíveis
- ❌ `tenant_id` vindo do request body — sempre do `auth()->user()`
- ❌ Senha ou token em texto plano no banco
- ❌ `$guarded = []` em Models — sempre `$fillable` explícito
- ❌ `v-html` sem sanitização com DOMPurify
- ❌ Secrets hardcoded no Dockerfile ou docker-compose.yml
- ❌ Porta do banco de dados exposta na VPS em produção
- ❌ Ignorar alertas de `composer audit` ou `pnpm audit`
- ❌ IDs sequenciais em URLs de recursos sensíveis — usar UUID
- ❌ Logar senhas, tokens ou dados pessoais completos
- ❌ Upload de arquivo sem validação de MIME type real
- ❌ Query sem scope de tenant (ver laravel-SKILL.md)
- ❌ Commitar o arquivo `.env` real no repositório

---

## 9. Dependências de Segurança Recomendadas

### Backend (composer)
```bash
composer require --dev larastan/larastan  # análise estática
```

### Frontend (pnpm)
```bash
pnpm add dompurify          # sanitização HTML
pnpm add -D @types/dompurify
pnpm add -D eslint eslint-plugin-vue @vue/eslint-config-typescript
```
