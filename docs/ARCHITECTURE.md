# Laravel Livewire Architecture Documentation

Dokumentasi lengkap arsitektur Laravel Livewire application dengan perbandingan terhadap React/Next.js.

---

## Daftar Isi

1. [Overview Arsitektur](#overview-arsitektur)
2. [Perbandingan dengan React/Next.js](#perbandingan-dengan-reactnextjs)
3. [Folder Structure](#folder-structure)
4. [Penjelasan Setiap Layer](#penjelasan-setiap-layer)
5. [Flow Request-Response](#flow-request-response)
6. [Contoh Implementasi](#contoh-implementasi)

---

## Overview Arsitektur

Laravel Livewire adalah framework yang memungkinkan membuat UI reaktif dan dinamis tanpa menulis JavaScript. Arsitektur ini adalah **server-side rendering dengan real-time interactivity**.

Skema umum:

```
User Browser
    ↓ (HTTP Request / WebSocket)
Vite (Asset Pipeline)
    ↓
Laravel Application
├── Routes (Routing)
├── Controllers (HTTP Logic)
├── Livewire Components (Reactive UI)
├── Models (Database Entities)
├── Views (Blade Templates)
└── Database (Data Storage)
```

---

## Perbandingan dengan React/Next.js

### Konsep Rendering

| Aspek                 | React/Next.js                            | Laravel Livewire                       |
| --------------------- | ---------------------------------------- | -------------------------------------- |
| **Render Location**   | Client-side + Server-side (SSR optional) | Server-side (default)                  |
| **State Management**  | Client-side (useState, Redux, Zustand)   | Server-side (Livewire component)       |
| **Real-time Updates** | WebSockets (manual setup)                | WebSockets (built-in via Laravel Echo) |
| **Language**          | JavaScript/TypeScript                    | PHP                                    |
| **Build Tool**        | Next.js built-in / Webpack               | Vite + Laravel Vite Plugin             |
| **Styling**           | CSS-in-JS atau CSS Modules               | Tailwind CSS (Vite integrated)         |

### Struktur Project Perbandingan

**React/Next.js:**

```
src/
├── pages/            # Route files (Next.js App Router)
├── components/       # Reusable React components
├── hooks/           # Custom React hooks
├── services/        # API calls
├── store/           # State management
└── styles/          # CSS files
```

**Laravel Livewire:**

```
app/
├── Http/Controllers/    # HTTP request handlers
├── Livewire/           # Component PHP classes (state + logic)
├── Models/             # Database models (Eloquent)
└── Actions/            # Business logic

resources/views/
├── components/         # Blade reusable components
├── livewire/          # Blade views for Livewire
└── layouts/           # Layout templates
```

---

## Folder Structure

Berikut struktur lengkap project:

```
.
├── app/                              # Backend application code
│   ├── Actions/                      # Reusable business logic actions
│   ├── Concerns/                     # Shared PHP traits untuk reusability
│   ├── Console/                      # Artisan commands
│   ├── Http/
│   │   └── Controllers/              # HTTP controllers (jika diperlukan)
│   ├── Livewire/                     # Livewire reactive components
│   │   ├── Actions/                  # Component-specific actions
│   │   └── Settings/                 # Livewire setting pages
│   ├── Models/                       # Eloquent models (database entities)
│   └── Providers/                    # Service providers (konfigurasi)
│
├── database/
│   ├── factories/                    # Factories untuk testing
│   ├── migrations/                   # Database schema migrations
│   └── seeders/                      # Database seeders
│
├── resources/
│   ├── css/
│   │   └── app.css                  # Global styles (Tailwind)
│   ├── js/
│   │   ├── app.js                   # Main JS entry point
│   │   └── passkeys.js              # Passkey authentication logic
│   └── views/                        # Blade templates
│       ├── components/               # Reusable Blade components
│       ├── flux/                     # Flux UI components (dari Flux package)
│       ├── layouts/                  # Layout templates
│       ├── livewire/                 # Livewire component views
│       ├── partials/                 # Partial template snippets
│       ├── dashboard.blade.php
│       └── welcome.blade.php
│
├── routes/
│   ├── web.php                       # Web routes (pages, forms)
│   ├── settings.php                  # Settings-related routes
│   ├── ai.php                        # AI-related routes
│   └── console.php                   # Console commands
│
├── tests/                            # Test files (Unit & Feature)
├── storage/                          # File storage (ignored in dev)
├── vendor/                           # Composer dependencies (ignored)
├── node_modules/                     # npm dependencies (ignored)
│
├── public/                           # Public assets (images, fonts)
├── bootstrap/                        # Laravel bootstrap files
├── config/                           # Configuration files
├── bootstrap/                        # Framework bootstrap
│
├── .env                              # Environment variables
├── composer.json                     # PHP dependencies
├── package.json                      # Node.js dependencies
├── vite.config.js                    # Vite configuration
├── tailwind.config.js                # Tailwind CSS configuration
└── phpunit.xml                       # PHPUnit configuration
```

---

## Penjelasan Setiap Layer

### 1. Routes Layer (`routes/`)

**Purpose:** Mendefinisikan URL endpoints dan menghubungkannya ke handlers.

**Dalam Laravel:**

```php
// routes/web.php
Route::view('/', 'welcome')->name('home');

Route::middleware(['auth', 'verified'])->group(function () {
    Route::view('dashboard', 'dashboard')->name('dashboard');
});
```

**Perbandingan Next.js:**

```typescript
// app/page.tsx - automatic routing
export default function Home() { ... }

// app/dashboard/page.tsx - protected route
export default function Dashboard() { ... }
```

**Perbedaan:**

- Laravel: Routes eksplisit di satu file
- Next.js: Routes berdasarkan file structure (file-based routing)

**Tipe-tipe Routes:**

- `Route::view()` - Render Blade view langsung
- `Route::get()` - HTTP GET request
- `Route::post()` - HTTP POST request
- `Route::middleware()` - Middleware group
- `Route::redirect()` - Redirect ke URL lain

**Contoh dengan Controller:**

```php
Route::post('/submit-form', [FormController::class, 'store']);
```

---

### 2. HTTP Controllers Layer (`app/Http/Controllers/`)

**Purpose:** Menangani business logic HTTP requests (POST forms, API calls).

Di project ini Controllers minimal karena menggunakan Livewire untuk interactivity. Namun tetap tersedia jika butuh endpoint khusus.

**Contoh struktur Controller:**

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class FormController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'email' => 'required|email',
        ]);

        // Business logic
        return redirect()->back()->with('status', 'Success!');
    }
}
```

**Perbandingan Next.js:**

```typescript
// app/api/form/route.ts
export async function POST(request: Request) {
    const data = await request.json();
    // Business logic
    return Response.json({ status: "success" });
}
```

---

### 3. Livewire Components Layer (`app/Livewire/`)

**Purpose:** Membuat UI reaktif yang dapat update tanpa page reload. Ini adalah core dari interactivity di Laravel.

**Struktur:**

- **PHP Class** (`App/Livewire/*.php`) - State + Logic + Methods
- **Blade View** (`resources/views/livewire/*.blade.php`) - HTML Template

**Contoh Livewire Component:**

```php
// app/Livewire/Counter.php
namespace App\Livewire;

use Livewire\Attributes\Reactive;
use Livewire\Component;

class Counter extends Component
{
    #[Reactive]
    public int $count = 0;

    // Method untuk handle user interaction
    public function increment(): void
    {
        $this->count++;
    }

    public function render()
    {
        return view('livewire.counter');
    }
}
```

```blade
{{-- resources/views/livewire/counter.blade.php --}}
<div>
    <p>Count: {{ $count }}</p>
    <button wire:click="increment">Increment</button>
</div>
```

**Perbandingan React:**

```typescript
// React Component
export function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

**Key Differences:**

| Aspek                | Livewire                            | React                          |
| -------------------- | ----------------------------------- | ------------------------------ |
| **State Location**   | Server (`public $count`)            | Client (`useState`)            |
| **Update Mechanism** | `wire:click` → Server → Update View | `onClick` → Local state update |
| **Language**         | PHP                                 | JavaScript/TypeScript          |
| **Rendering**        | Server-side                         | Client-side (hydration)        |

**Livewire Component Lifecycle:**

```
1. User interacts (wire:click, wire:model)
   ↓
2. Request sent ke server (WebSocket/HTTP)
   ↓
3. Component method executed di server
   ↓
4. State updated
   ↓
5. View re-rendered di server
   ↓
6. Only changed HTML sent ke client
   ↓
7. DOM updated dengan Alpine.js
```

---

### 4. Models Layer (`app/Models/`)

**Purpose:** Represent database tables sebagai PHP objects (Eloquent ORM).

**Contoh:**

```php
// app/Models/User.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $fillable = ['name', 'email', 'password'];
}
```

**Perbandingan dengan Next.js + Prisma:**

```typescript
// prisma/schema.prisma
model User {
    id    Int     @id @default(autoincrement())
    name  String
    email String  @unique
}

// usage
const user = await prisma.user.findUnique({ where: { id: 1 } });
```

**Eloquent Methods:**

```php
User::find(1);                          // Cari by ID
User::where('email', 'test@test.com')->first();
User::all();                            // Get semua
$user->update(['name' => 'John']);
$user->delete();
```

---

### 5. Views Layer (`resources/views/`)

**Purpose:** HTML templates yang di-render server-side dengan Blade templating engine.

**Blade vs React JSX:**

**Blade (Laravel):**

```blade
<!-- resources/views/livewire/user-form.blade.php -->
<form wire:submit="save">
    <input type="text" wire:model="name" placeholder="Name">
    <button type="submit">Save</button>

    @if($errors->any())
        <ul>
            @foreach($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    @endif
</form>
```

**React (JSX):**

```typescript
// components/UserForm.tsx
export function UserForm() {
    const [name, setName] = useState('');
    const [errors, setErrors] = useState<string[]>([]);

    return (
        <form onSubmit={handleSave}>
            <input
                type="text"
                value={name}
                onChange={(e) => setName(e.target.value)}
                placeholder="Name"
            />
            <button type="submit">Save</button>

            {errors.length > 0 && (
                <ul>
                    {errors.map((error) => (
                        <li key={error}>{error}</li>
                    ))}
                </ul>
            )}
        </form>
    );
}
```

**Blade Syntax Penting:**

- `{{ $variable }}` - Echo variable (escaped)
- `{!! $html !!}` - Echo raw HTML (unescaped)
- `@if/@else/@endif` - Conditional
- `@foreach/$item in $items/@endforeach` - Loop
- `@csrf` - CSRF token
- `wire:model="property"` - Two-way binding
- `wire:click="method"` - Event handler
- `<x-component-name />` - Component inclusion
- `{{ route('name') }}` - Generate route URL

---

### 6. Components Layer (`resources/views/components/`)

**Purpose:** Reusable UI components (Blade components).

**Blade Component:**

```blade
<!-- resources/views/components/button.blade.php -->
@props(['variant' => 'primary', 'disabled' => false])

<button
    {{ $attributes->merge(['class' => "btn btn-{$variant}"]) }}
    {{ $disabled ? 'disabled' : '' }}
>
    {{ $slot }}
</button>
```

**Usage:**

```blade
<x-button variant="secondary">Click me</x-button>
```

**Perbandingan React:**

```typescript
// components/Button.tsx
interface ButtonProps {
    variant?: 'primary' | 'secondary';
    disabled?: boolean;
    children: React.ReactNode;
}

export function Button({
    variant = 'primary',
    disabled = false,
    children,
}: ButtonProps) {
    return (
        <button className={`btn btn-${variant}`} disabled={disabled}>
            {children}
        </button>
    );
}
```

---

### 7. Database Layer

**Migrations:** Define database schema

```php
// database/migrations/2024_01_01_create_users_table.php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamp('created_at')->useCurrent();
});
```

**Factories:** Generate test data

```php
// database/factories/UserFactory.php
public function definition(): array
{
    return [
        'name' => fake()->name(),
        'email' => fake()->unique()->safeEmail(),
    ];
}
```

**Seeders:** Populate database

```php
// database/seeders/UserSeeder.php
User::factory()->count(10)->create();
```

---

### 8. Actions Layer (`app/Actions/`)

**Purpose:** Encapsulate reusable business logic (service layer).

**Contoh:**

```php
// app/Actions/CreateUserAction.php
namespace App\Actions;

class CreateUserAction
{
    public function execute(array $data): User
    {
        return User::create($data);
    }
}
```

**Usage:**

```php
$action = new CreateUserAction();
$user = $action->execute(['name' => 'John', 'email' => 'john@example.com']);
```

---

### 9. Concerns Layer (`app/Concerns/`)

**Purpose:** PHP Traits untuk share logic di multiple classes.

**Contoh:**

```php
// app/Concerns/HasTimestamps.php
trait HasTimestamps
{
    public function getHumanReadableDate()
    {
        return $this->created_at->format('d/m/Y');
    }
}

// Usage di Model
class Post extends Model
{
    use HasTimestamps;
}
```

---

## Flow Request-Response

### Scenario 1: Page View

```
1. User visit: https://example.com/dashboard
   ↓
2. Browser sends GET request
   ↓
3. Laravel routes (routes/web.php)
   ↓
4. Route handler: Route::view('dashboard', 'dashboard')
   ↓
5. Blade view rendered (resources/views/dashboard.blade.php)
   ↓
6. HTML sent to browser
   ↓
7. Vite loads CSS + JS + Alpine.js (untuk Livewire interactivity)
   ↓
8. Page displayed
```

### Scenario 2: Livewire Component Interaction

```
1. User clicks button: <button wire:click="increment">
   ↓
2. JavaScript intercepts click (Alpine.js)
   ↓
3. WebSocket/HTTP request ke server
   {
       "method": "increment",
       "component": "Counter"
   }
   ↓
4. Laravel calls Component method: Counter::increment()
   ↓
5. Component state updated
   ↓
6. View re-rendered
   ↓
7. Only changed HTML returned
   ↓
8. Alpine.js updates DOM
   ↓
9. User sees update instantly (no page reload)
```

### Scenario 3: Form Submission

```
1. User fills form dan submit: <form wire:submit="save">
   ↓
2. Form data validated (client-side Alpine.js first)
   ↓
3. POST request ke server (dari Livewire component)
   ↓
4. Laravel validates data (server-side)
   ↓
5. If invalid: errors returned, view re-rendered dengan errors
   If valid: save ke database, redirect atau show success message
   ↓
6. Response sent ke browser
   ↓
7. DOM updated
```

---

## Contoh Implementasi

### Contoh 1: Simple Todo List (Livewire)

**PHP Component:**

```php
// app/Livewire/TodoList.php
namespace App\Livewire;

use Livewire\Component;

class TodoList extends Component
{
    public array $todos = [];
    public string $newTodo = '';

    public function addTodo(): void
    {
        if (empty($this->newTodo)) {
            return;
        }

        $this->todos[] = [
            'id' => uniqid(),
            'text' => $this->newTodo,
            'completed' => false,
        ];

        $this->newTodo = '';
    }

    public function toggleTodo(string $id): void
    {
        foreach ($this->todos as &$todo) {
            if ($todo['id'] === $id) {
                $todo['completed'] = !$todo['completed'];
            }
        }
    }

    public function deleteTodo(string $id): void
    {
        $this->todos = array_filter(
            $this->todos,
            fn($todo) => $todo['id'] !== $id
        );
    }

    public function render()
    {
        return view('livewire.todo-list');
    }
}
```

**Blade View:**

```blade
<!-- resources/views/livewire/todo-list.blade.php -->
<div class="space-y-4">
    <div class="flex gap-2">
        <input
            type="text"
            wire:model="newTodo"
            placeholder="Add a new todo"
            class="flex-1 px-3 py-2 border rounded"
        />
        <button
            wire:click="addTodo"
            class="px-4 py-2 bg-blue-500 text-white rounded"
        >
            Add
        </button>
    </div>

    <ul class="space-y-2">
        @foreach($todos as $todo)
            <li class="flex items-center gap-2 p-2 border rounded">
                <input
                    type="checkbox"
                    wire:click="toggleTodo('{{ $todo['id'] }}')"
                    @checked($todo['completed'])
                />
                <span class="@if($todo['completed']) line-through @endif">
                    {{ $todo['text'] }}
                </span>
                <button
                    wire:click="deleteTodo('{{ $todo['id'] }}')"
                    class="ml-auto text-red-500"
                >
                    Delete
                </button>
            </li>
        @endforeach
    </ul>
</div>
```

**React Equivalent:**

```typescript
export function TodoList() {
    const [todos, setTodos] = useState([]);
    const [newTodo, setNewTodo] = useState('');

    const addTodo = () => {
        if (!newTodo) return;
        setTodos([
            ...todos,
            { id: Date.now(), text: newTodo, completed: false },
        ]);
        setNewTodo('');
    };

    const toggleTodo = (id) => {
        setTodos(
            todos.map((todo) =>
                todo.id === id ? { ...todo, completed: !todo.completed } : todo
            )
        );
    };

    const deleteTodo = (id) => {
        setTodos(todos.filter((todo) => todo.id !== id));
    };

    return (
        <div className="space-y-4">
            <div className="flex gap-2">
                <input
                    type="text"
                    value={newTodo}
                    onChange={(e) => setNewTodo(e.target.value)}
                    placeholder="Add a new todo"
                    className="flex-1 px-3 py-2 border rounded"
                />
                <button
                    onClick={addTodo}
                    className="px-4 py-2 bg-blue-500 text-white rounded"
                >
                    Add
                </button>
            </div>

            <ul className="space-y-2">
                {todos.map((todo) => (
                    <li
                        key={todo.id}
                        className="flex items-center gap-2 p-2 border rounded"
                    >
                        <input
                            type="checkbox"
                            checked={todo.completed}
                            onChange={() => toggleTodo(todo.id)}
                        />
                        <span
                            className={
                                todo.completed ? 'line-through' : ''
                            }
                        >
                            {todo.text}
                        </span>
                        <button
                            onClick={() => deleteTodo(todo.id)}
                            className="ml-auto text-red-500"
                        >
                            Delete
                        </button>
                    </li>
                ))}
            </ul>
        </div>
    );
}
```

**Key Differences:**

- Livewire: State di server, automatic synchronization
- React: State di client, manual update handling

---

### Contoh 2: User Registration dengan Database

**Database Migration:**

```php
// database/migrations/2024_01_01_create_users_table.php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->string('password');
    $table->timestamps();
});
```

**Model:**

```php
// app/Models/User.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $fillable = ['name', 'email', 'password'];

    protected $hidden = ['password'];

    protected function casts(): array
    {
        return [
            'password' => 'hashed',
        ];
    }
}
```

**Livewire Component:**

```php
// app/Livewire/RegisterUser.php
namespace App\Livewire;

use App\Models\User;
use Livewire\Component;
use Illuminate\Validation\ValidationException;

class RegisterUser extends Component
{
    public string $name = '';
    public string $email = '';
    public string $password = '';
    public string $passwordConfirmation = '';

    public function register(): void
    {
        try {
            $validated = $this->validate([
                'name' => 'required|string|max:255',
                'email' => 'required|email|unique:users',
                'password' => 'required|min:8|confirmed',
            ]);

            User::create($validated);

            redirect()->route('login')
                ->with('status', 'Registration successful!');
        } catch (ValidationException $e) {
            // Errors automatically added to $errors
        }
    }

    public function render()
    {
        return view('livewire.register-user');
    }
}
```

**Blade View:**

```blade
<!-- resources/views/livewire/register-user.blade.php -->
<form wire:submit="register" class="space-y-4">
    <div>
        <label class="block text-sm font-medium">Name</label>
        <input
            type="text"
            wire:model="name"
            class="w-full px-3 py-2 border rounded"
        />
        @error('name')
            <span class="text-red-500 text-sm">{{ $message }}</span>
        @enderror
    </div>

    <div>
        <label class="block text-sm font-medium">Email</label>
        <input
            type="email"
            wire:model="email"
            class="w-full px-3 py-2 border rounded"
        />
        @error('email')
            <span class="text-red-500 text-sm">{{ $message }}</span>
        @enderror
    </div>

    <div>
        <label class="block text-sm font-medium">Password</label>
        <input
            type="password"
            wire:model="password"
            class="w-full px-3 py-2 border rounded"
        />
        @error('password')
            <span class="text-red-500 text-sm">{{ $message }}</span>
        @enderror
    </div>

    <div>
        <label class="block text-sm font-medium">Confirm Password</label>
        <input
            type="password"
            wire:model="passwordConfirmation"
            class="w-full px-3 py-2 border rounded"
        />
    </div>

    <button type="submit" class="w-full px-4 py-2 bg-blue-500 text-white rounded">
        Register
    </button>
</form>
```

---

## Terminologi Penting

**Blade** - Templating engine Laravel (PHP-based)

**Livewire** - Framework untuk reactive UI tanpa JavaScript

**Eloquent** - ORM (Object-Relational Mapping) untuk Laravel

**Migration** - Version control untuk database schema

**Middleware** - HTTP request/response interceptor

**Route** - URL endpoint mapping

**Component** - Reusable UI building block

**Echo** - Real-time broadcasting (WebSockets)

**Vite** - Modern frontend build tool

---

## Kesimpulan

Laravel Livewire menggabungkan kekuatan backend Laravel dengan interactivity frontend modern, tanpa perlu belajar JavaScript framework kompleks. Cocok untuk:

- Aplikasi dengan real-time UI updates
- Admin dashboards
- Internal tools
- Prototype cepat
- Team yang lebih comfortable dengan backend

Tidak ideal untuk:

- Single Page Applications (SPA) yang fully client-side
- Mobile apps
- Highly interactive games
- Offline-first applications
