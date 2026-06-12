# Feature Development Workflow di Laravel

Panduan lengkap untuk membuat fitur baru di Laravel Livewire, dengan perbandingan ke Golang Hexagonal Architecture.

---

## Daftar Isi

1. [Perbandingan Arsitektur](#perbandingan-arsitektur)
2. [Workflow Development Fitur](#workflow-development-fitur)
3. [Step-by-Step: Product Feature](#step-by-step-product-feature)
4. [File Organization](#file-organization)
5. [Testing Strategy](#testing-strategy)
6. [Common Patterns](#common-patterns)

---

## Perbandingan Arsitektur

### Golang Hexagonal Architecture

Di Golang Hexagonal, layer development dimulai dari core:

```
1. Domain/Core Model
   ├── Interface (contract)
   └── Entity

2. Use Case/Application Layer
   └── Business Logic

3. Adapter/Port Layer
   ├── Repository (data)
   └── Service (external)

4. Framework/Driver Layer
   ├── HTTP Handler
   └── Database Driver
```

**Workflow membuat fitur:**

```
Domain Model → Use Case → Repository Interface →
Repository Implementation → HTTP Handler → Test
```

### Laravel Livewire Architecture

Laravel tidak harus strict layer separation, tapi best practice:

```
1. Database (Schema/Migration)
   ↓
2. Model (Eloquent ORM)
   ↓
3. Business Logic (Action/Service)
   ↓
4. UI Layer (Livewire Component / View)
   ↓
5. Route (Endpoint)
   ↓
6. Test (Feature/Unit)
```

---

## Workflow Development Fitur

### Overview

Untuk membuat fitur Product (contoh):

```
Step 1: Database Layer
├── Create Migration
└── Define Schema

Step 2: Model Layer
├── Create Eloquent Model
├── Define relationships
└── Create Factory & Seeder

Step 3: Business Logic Layer
├── Create Action/Service class
└── Implement business rules

Step 4: UI Layer
├── Create Livewire Component
├── Define state & methods
└── Create Blade view

Step 5: Routing Layer
├── Define route
└── Attach middleware

Step 6: Testing Layer
├── Feature tests
└── Unit tests

Step 7: Frontend Assets (optional)
├── CSS styling
└── Alpine.js interactions
```

---

## Step-by-Step: Product Feature

Kita akan membuat fitur Product Management lengkap dari awal.

---

### Step 1: Database Layer

**A. Create Migration**

```bash
php artisan make:migration create_products_table
```

**File: `database/migrations/YYYY_MM_DD_HHMMSS_create_products_table.php`**

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('slug')->unique();
            $table->text('description')->nullable();
            $table->decimal('price', 8, 2);
            $table->integer('quantity')->default(0);
            $table->string('sku')->unique();
            $table->boolean('is_active')->default(true);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('products');
    }
};
```

**Penjelasan:**

- `$table->id()` - Auto increment primary key
- `$table->decimal('price', 8, 2)` - Price dengan 2 decimal places
- `$table->unique()` - Unique constraint
- `$table->timestamps()` - created_at & updated_at
- `down()` - Untuk rollback migration

**B. Run Migration**

```bash
php artisan migrate
```

Perbandingan Golang:

```go
// Golang: struct definition (domain model)
type Product struct {
    ID          uint
    Name        string
    Description string
    Price       decimal.Decimal
    Quantity    int
    SKU         string
    IsActive    bool
}
```

---

### Step 2: Model Layer

**A. Create Model**

```bash
php artisan make:model Product --factory
```

**File: `app/Models/Product.php`**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Product extends Model
{
    use HasFactory;

    protected $fillable = [
        'name',
        'slug',
        'description',
        'price',
        'quantity',
        'sku',
        'is_active',
    ];

    protected function casts(): array
    {
        return [
            'price' => 'decimal:2',
            'is_active' => 'boolean',
            'created_at' => 'datetime',
            'updated_at' => 'datetime',
        ];
    }

    // Relationships (jika ada)
    // public function category()
    // {
    //     return $this->belongsTo(Category::class);
    // }

    // Query scopes
    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }

    public function scopeOutOfStock($query)
    {
        return $query->where('quantity', '<=', 0);
    }

    // Accessors / Mutators
    public function getFormattedPriceAttribute(): string
    {
        return 'Rp ' . number_format($this->price, 0, ',', '.');
    }
}
```

**Penjelasan:**

- `$fillable` - Fields yang bisa mass-assign
- `casts()` - Type casting untuk properties
- `scopeActive()` - Query scope untuk filter active products
- `getFormattedPriceAttribute()` - Accessor untuk format price

**B. Create Factory (untuk testing)**

File: `database/factories/ProductFactory.php` (auto-created)

```php
<?php

namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;

class ProductFactory extends Factory
{
    public function definition(): array
    {
        return [
            'name' => $this->faker->word(),
            'slug' => $this->faker->slug(),
            'description' => $this->faker->paragraph(),
            'price' => $this->faker->randomFloat(2, 10, 1000),
            'quantity' => $this->faker->randomInt(0, 100),
            'sku' => $this->faker->unique()->ean8(),
            'is_active' => true,
        ];
    }

    public function inactive(): self
    {
        return $this->state(fn (array $attributes) => [
            'is_active' => false,
        ]);
    }
}
```

**C. Create Seeder (populate test data)**

```bash
php artisan make:seeder ProductSeeder
```

File: `database/seeders/ProductSeeder.php`

```php
<?php

namespace Database\Seeders;

use App\Models\Product;
use Illuminate\Database\Seeder;

class ProductSeeder extends Seeder
{
    public function run(): void
    {
        Product::factory()->count(10)->create();
    }
}
```

Perbandingan Golang (Repository Pattern):

```go
// Golang: repository interface (port)
type ProductRepository interface {
    Create(ctx context.Context, product *Product) error
    FindByID(ctx context.Context, id uint) (*Product, error)
    Update(ctx context.Context, product *Product) error
    Delete(ctx context.Context, id uint) error
}

// Implementation
type postgresProductRepository struct {
    db *sql.DB
}

func (r *postgresProductRepository) Create(ctx context.Context, p *Product) error {
    // SQL query
}
```

**Di Laravel:** Model + Eloquent = Repository otomatis (implicit)

---

### Step 3: Business Logic Layer

**A. Create Action (Service layer)**

```bash
php artisan make:class Actions/CreateProductAction
```

File: `app/Actions/CreateProductAction.php`

```php
<?php

namespace App\Actions;

use App\Models\Product;
use Illuminate\Support\Str;

class CreateProductAction
{
    /**
     * Membuat product baru dengan validasi business logic
     *
     * @param array $data
     * @return Product
     */
    public function execute(array $data): Product
    {
        // Generate slug dari name jika tidak ada
        if (empty($data['slug'])) {
            $data['slug'] = Str::slug($data['name']);
        }

        // Generate SKU jika tidak ada
        if (empty($data['sku'])) {
            $data['sku'] = $this->generateSKU();
        }

        // Business rule: price harus positive
        if ($data['price'] <= 0) {
            throw new \InvalidArgumentException('Price must be greater than 0');
        }

        return Product::create($data);
    }

    private function generateSKU(): string
    {
        return 'PROD-' . Str::uuid();
    }
}
```

**B. Create Update Action**

File: `app/Actions/UpdateProductAction.php`

```php
<?php

namespace App\Actions;

use App\Models\Product;

class UpdateProductAction
{
    /**
     * Update product dengan business logic
     *
     * @param Product $product
     * @param array $data
     * @return Product
     */
    public function execute(Product $product, array $data): Product
    {
        // Business rule: tidak boleh reduce quantity jika sudah sold
        if (isset($data['quantity']) && $data['quantity'] < $product->quantity) {
            // Optional: log atau notify
        }

        $product->update($data);

        return $product;
    }
}
```

**C. Create Delete Action**

File: `app/Actions/DeleteProductAction.php`

```php
<?php

namespace App\Actions;

use App\Models\Product;

class DeleteProductAction
{
    /**
     * Delete product dengan soft delete
     *
     * @param Product $product
     * @return bool
     */
    public function execute(Product $product): bool
    {
        // Business rule: only delete if quantity = 0
        if ($product->quantity > 0) {
            throw new \DomainException('Cannot delete product with remaining quantity');
        }

        return $product->delete();
    }
}
```

Perbandingan Golang (Use Case):

```go
// Golang: use case / application service
type CreateProductUseCase struct {
    repo ProductRepository
}

func (uc *CreateProductUseCase) Execute(ctx context.Context, input CreateProductInput) (*Product, error) {
    // Validation & business logic
    product := &Product{...}
    return uc.repo.Create(ctx, product)
}
```

---

### Step 4: UI Layer - Livewire Component

**A. Create Livewire Component**

```bash
php artisan make:livewire Products/ProductList
```

**File: `app/Livewire/Products/ProductList.php`**

```php
<?php

namespace App\Livewire\Products;

use App\Models\Product;
use Livewire\Component;
use Livewire\Attributes\Pagination;
use Livewire\WithPagination;

class ProductList extends Component
{
    use WithPagination;

    public string $search = '';
    public string $sortBy = 'name';
    public string $sortDirection = 'asc';

    // Reset pagination ketika search berubah
    #[\Livewire\Attributes\On('search')]
    public function updatingSearch(): void
    {
        $this->resetPage();
    }

    /**
     * Get products dengan filter & sorting
     */
    private function getProducts()
    {
        return Product::query()
            ->when($this->search, function ($query) {
                $query->where('name', 'like', "%{$this->search}%")
                    ->orWhere('sku', 'like', "%{$this->search}%");
            })
            ->orderBy($this->sortBy, $this->sortDirection)
            ->paginate(15);
    }

    public function sortBy(string $column): void
    {
        $this->sortDirection = $this->sortBy === $column && $this->sortDirection === 'asc' ? 'desc' : 'asc';
        $this->sortBy = $column;
    }

    public function render()
    {
        return view('livewire.products.product-list', [
            'products' => $this->getProducts(),
        ]);
    }
}
```

**B. Create Edit Component**

```bash
php artisan make:livewire Products/EditProduct
```

**File: `app/Livewire/Products/EditProduct.php`**

```php
<?php

namespace App\Livewire\Products;

use App\Actions\UpdateProductAction;
use App\Models\Product;
use Livewire\Component;

class EditProduct extends Component
{
    public Product $product;

    public string $name = '';
    public string $description = '';
    public float $price = 0;
    public int $quantity = 0;
    public string $sku = '';

    public function mount(Product $product): void
    {
        $this->product = $product;
        $this->name = $product->name;
        $this->description = $product->description ?? '';
        $this->price = (float) $product->price;
        $this->quantity = $product->quantity;
        $this->sku = $product->sku;
    }

    public function save(): void
    {
        $validated = $this->validate([
            'name' => 'required|string|max:255',
            'description' => 'nullable|string',
            'price' => 'required|numeric|min:0.01',
            'quantity' => 'required|integer|min:0',
            'sku' => 'required|string|unique:products,sku,' . $this->product->id,
        ]);

        $action = new UpdateProductAction();
        $action->execute($this->product, $validated);

        $this->dispatch('product-updated');
        session()->flash('status', 'Product updated successfully!');
    }

    public function render()
    {
        return view('livewire.products.edit-product');
    }
}
```

**C. Create Create Component**

```bash
php artisan make:livewire Products/CreateProduct
```

**File: `app/Livewire/Products/CreateProduct.php`**

```php
<?php

namespace App\Livewire\Products;

use App\Actions\CreateProductAction;
use Livewire\Component;

class CreateProduct extends Component
{
    public string $name = '';
    public string $description = '';
    public float $price = 0;
    public int $quantity = 0;
    public string $sku = '';

    public function save(): void
    {
        $validated = $this->validate([
            'name' => 'required|string|max:255',
            'description' => 'nullable|string',
            'price' => 'required|numeric|min:0.01',
            'quantity' => 'required|integer|min:0',
            'sku' => 'required|string|unique:products',
        ]);

        try {
            $action = new CreateProductAction();
            $product = $action->execute($validated);

            $this->dispatch('product-created', productId: $product->id);
            $this->reset();
            session()->flash('status', 'Product created successfully!');
        } catch (\InvalidArgumentException $e) {
            session()->flash('error', $e->getMessage());
        }
    }

    public function render()
    {
        return view('livewire.products.create-product');
    }
}
```

---

### Step 5: View Layer (Blade Templates)

**A. Product List View**

File: `resources/views/livewire/products/product-list.blade.php`

```blade
<div class="space-y-4">
    <div class="flex justify-between items-center">
        <h2 class="text-2xl font-bold">Products</h2>
        <button wire:click="$dispatch('show-create-modal')" class="px-4 py-2 bg-blue-500 text-white rounded">
            + New Product
        </button>
    </div>

    <!-- Search Bar -->
    <input
        type="text"
        wire:model.live="search"
        placeholder="Search by name or SKU..."
        class="w-full px-4 py-2 border rounded"
    />

    <!-- Table -->
    <div class="overflow-x-auto">
        <table class="w-full border-collapse border">
            <thead class="bg-gray-100">
                <tr>
                    <th class="border p-2 text-left">
                        <button wire:click="sortBy('name')" class="hover:underline">
                            Name {{ $sortBy === 'name' ? ($sortDirection === 'asc' ? '↑' : '↓') : '' }}
                        </button>
                    </th>
                    <th class="border p-2 text-left">SKU</th>
                    <th class="border p-2 text-right">
                        <button wire:click="sortBy('price')" class="hover:underline">
                            Price {{ $sortBy === 'price' ? ($sortDirection === 'asc' ? '↑' : '↓') : '' }}
                        </button>
                    </th>
                    <th class="border p-2 text-right">Quantity</th>
                    <th class="border p-2 text-center">Actions</th>
                </tr>
            </thead>
            <tbody>
                @forelse($products as $product)
                    <tr class="hover:bg-gray-50">
                        <td class="border p-2">{{ $product->name }}</td>
                        <td class="border p-2">{{ $product->sku }}</td>
                        <td class="border p-2 text-right">{{ $product->formatted_price }}</td>
                        <td class="border p-2 text-right">{{ $product->quantity }}</td>
                        <td class="border p-2 text-center space-x-2">
                            <button
                                wire:click="$dispatch('show-edit-modal', { id: {{ $product->id }} })"
                                class="text-blue-500 hover:underline"
                            >
                                Edit
                            </button>
                            <button
                                wire:click="$dispatch('delete-product', { id: {{ $product->id }} })"
                                class="text-red-500 hover:underline"
                            >
                                Delete
                            </button>
                        </td>
                    </tr>
                @empty
                    <tr>
                        <td colspan="5" class="border p-4 text-center text-gray-500">
                            No products found.
                        </td>
                    </tr>
                @endforelse
            </tbody>
        </table>
    </div>

    <!-- Pagination -->
    <div class="mt-4">
        {{ $products->links() }}
    </div>
</div>
```

**B. Create Product Form**

File: `resources/views/livewire/products/create-product.blade.php`

```blade
<div class="space-y-4">
    <h3 class="text-xl font-bold">Create New Product</h3>

    <form wire:submit="save" class="space-y-4">
        <div>
            <label class="block text-sm font-medium">Product Name</label>
            <input
                type="text"
                wire:model="name"
                placeholder="Enter product name"
                class="w-full px-3 py-2 border rounded"
            />
            @error('name')
                <span class="text-red-500 text-sm">{{ $message }}</span>
            @enderror
        </div>

        <div>
            <label class="block text-sm font-medium">Description</label>
            <textarea
                wire:model="description"
                placeholder="Enter description"
                class="w-full px-3 py-2 border rounded"
                rows="3"
            ></textarea>
            @error('description')
                <span class="text-red-500 text-sm">{{ $message }}</span>
            @enderror
        </div>

        <div class="grid grid-cols-2 gap-4">
            <div>
                <label class="block text-sm font-medium">Price</label>
                <input
                    type="number"
                    wire:model="price"
                    step="0.01"
                    placeholder="0.00"
                    class="w-full px-3 py-2 border rounded"
                />
                @error('price')
                    <span class="text-red-500 text-sm">{{ $message }}</span>
                @enderror
            </div>

            <div>
                <label class="block text-sm font-medium">Quantity</label>
                <input
                    type="number"
                    wire:model="quantity"
                    placeholder="0"
                    class="w-full px-3 py-2 border rounded"
                />
                @error('quantity')
                    <span class="text-red-500 text-sm">{{ $message }}</span>
                @enderror
            </div>
        </div>

        <div>
            <label class="block text-sm font-medium">SKU</label>
            <input
                type="text"
                wire:model="sku"
                placeholder="Auto-generated if empty"
                class="w-full px-3 py-2 border rounded"
            />
            @error('sku')
                <span class="text-red-500 text-sm">{{ $message }}</span>
            @enderror
        </div>

        <button type="submit" class="w-full px-4 py-2 bg-blue-500 text-white rounded">
            Create Product
        </button>
    </form>
</div>
```

---

### Step 6: Routing Layer

File: `routes/web.php` (atau `routes/products.php`)

```php
<?php

use App\Livewire\Products\ProductList;
use App\Livewire\Products\CreateProduct;
use App\Livewire\Products\EditProduct;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth', 'verified'])->group(function () {
    // Product Management
    Route::get('/products', ProductList::class)->name('products.list');
    Route::get('/products/{product}/edit', EditProduct::class)->name('products.edit');

    // Modal forms (if using)
    Route::get('/products/create', CreateProduct::class)->name('products.create');
});
```

Perbandingan Golang (HTTP Handler):

```go
// Golang: HTTP handler
type ProductHandler struct {
    createUC *CreateProductUseCase
}

func (h *ProductHandler) Create(w http.ResponseWriter, r *http.Request) {
    // Parse request
    // Call use case
    // Return response
}

// Router
router.POST("/products", h.Create)
```

---

### Step 7: Testing Layer

**A. Create Feature Test**

```bash
php artisan make:test ProductManagementTest --pest
```

**File: `tests/Feature/ProductManagementTest.php`**

```php
<?php

use App\Models\Product;
use App\Livewire\Products\ProductList;
use App\Livewire\Products\CreateProduct;
use Livewire\Livewire;

describe('Product Management', function () {
    beforeEach(function () {
        $this->actingAs($this->createUser()); // helper or factory
    });

    it('displays product list', function () {
        Product::factory()->count(3)->create();

        Livewire::test(ProductList::class)
            ->assertViewHas('products')
            ->assertSee('Products');
    });

    it('can search products', function () {
        $product = Product::factory()->create(['name' => 'Laptop Pro']);
        Product::factory()->create(['name' => 'Mouse']);

        Livewire::test(ProductList::class)
            ->set('search', 'Laptop')
            ->assertSee('Laptop Pro')
            ->assertDontSee('Mouse');
    });

    it('can create product', function () {
        Livewire::test(CreateProduct::class)
            ->set('name', 'New Product')
            ->set('price', 100)
            ->set('quantity', 10)
            ->set('sku', 'SKU-001')
            ->call('save')
            ->assertDispatched('product-created');

        $this->assertDatabaseHas('products', [
            'name' => 'New Product',
        ]);
    });

    it('validates price must be positive', function () {
        Livewire::test(CreateProduct::class)
            ->set('name', 'Product')
            ->set('price', -100)
            ->set('quantity', 10)
            ->set('sku', 'SKU-001')
            ->call('save')
            ->assertHasErrors(['price']);
    });

    it('can update product', function () {
        $product = Product::factory()->create();

        Livewire::test(EditProduct::class, ['product' => $product])
            ->set('name', 'Updated Name')
            ->call('save')
            ->assertDispatched('product-updated');

        $this->assertDatabaseHas('products', [
            'id' => $product->id,
            'name' => 'Updated Name',
        ]);
    });
});
```

**B. Create Unit Test untuk Action**

```bash
php artisan make:test CreateProductActionTest --pest --unit
```

**File: `tests/Unit/CreateProductActionTest.php`**

```php
<?php

use App\Actions\CreateProductAction;

describe('CreateProductAction', function () {
    it('creates product with valid data', function () {
        $action = new CreateProductAction();

        $product = $action->execute([
            'name' => 'Test Product',
            'price' => 100,
            'quantity' => 10,
        ]);

        expect($product->id)->toBeGreaterThan(0)
            ->and($product->name)->toBe('Test Product')
            ->and($product->slug)->toBe('test-product');
    });

    it('throws error when price is invalid', function () {
        $action = new CreateProductAction();

        $action->execute([
            'name' => 'Test',
            'price' => 0,
            'quantity' => 10,
        ]);
    })->throws(\InvalidArgumentException::class);

    it('generates unique sku', function () {
        $action = new CreateProductAction();

        $product1 = $action->execute([
            'name' => 'Product 1',
            'price' => 100,
            'quantity' => 10,
        ]);

        $product2 = $action->execute([
            'name' => 'Product 2',
            'price' => 100,
            'quantity' => 10,
        ]);

        expect($product1->sku)->not->toBe($product2->sku);
    });
});
```

**Run tests:**

```bash
php artisan test --compact
```

---

## File Organization

Untuk fitur Product, struktur file yang dibuat:

```
app/
├── Actions/
│   ├── CreateProductAction.php      ← Business logic
│   ├── UpdateProductAction.php
│   └── DeleteProductAction.php
├── Livewire/
│   └── Products/
│       ├── ProductList.php          ← Component state & logic
│       ├── CreateProduct.php
│       └── EditProduct.php
└── Models/
    └── Product.php                  ← Eloquent model

database/
├── migrations/
│   └── YYYY_MM_DD_create_products_table.php
├── factories/
│   └── ProductFactory.php
└── seeders/
    └── ProductSeeder.php

resources/views/
└── livewire/
    └── products/
        ├── product-list.blade.php   ← Templates
        ├── create-product.blade.php
        └── edit-product.blade.php

routes/
└── web.php                          ← Route definitions

tests/
├── Feature/
│   └── ProductManagementTest.php    ← Feature tests
└── Unit/
    └── CreateProductActionTest.php  ← Unit tests
```

---

## Testing Strategy

### Layer-by-layer Testing

**1. Unit Tests (Action Layer)**

Test business logic in isolation:

```php
it('validates business rules', function () {
    // Test action without database
});
```

**2. Feature Tests (Integration)**

Test complete workflow:

```php
it('user can create product via UI', function () {
    Livewire::test(CreateProduct::class)
        ->call('save');
});
```

**3. Database Tests**

Test data persistence:

```php
it('persists to database', function () {
    $this->assertDatabaseHas('products', [...]);
});
```

### Test Structure untuk Product

```
Test Pyramid:
         ▲
        /│\
       / │ \  Feature Tests (Integration) - 30%
      /  │  \
     /───┼───\  Unit Tests (Business Logic) - 50%
    /    │    \
   /─────┼─────\ Database Tests - 20%
  ▼─────────────▼
```

---

## Common Patterns

### Pattern 1: Action with Validation

```php
class CreateProductAction
{
    public function execute(array $data): Product
    {
        // Validation
        $validated = validator($data, [...])
            ->validate();

        // Business logic
        // Persist
        return Product::create($validated);
    }
}
```

### Pattern 2: Event Dispatching

```php
class CreateProductAction
{
    public function execute(array $data): Product
    {
        $product = Product::create($data);

        // Dispatch event
        event(new ProductCreated($product));

        return $product;
    }
}
```

Usage di component:

```php
#[\Livewire\Attributes\On('product-created')]
public function handleProductCreated(): void
{
    $this->products = $this->getProducts();
}
```

### Pattern 3: Authorization

```php
class EditProduct extends Component
{
    public function save(): void
    {
        $this->authorize('update', $this->product);

        // ...
    }
}
```

### Pattern 4: Query Optimization

```php
class ProductList extends Component
{
    private function getProducts()
    {
        return Product::query()
            ->with('category')                  ← Eager load
            ->select('id', 'name', 'price')    ← Only needed columns
            ->when($this->search, fn($q) =>
                $q->where('name', 'like', "%{$this->search}%")
            )
            ->paginate(15);
    }
}
```

### Pattern 5: Form State Management

```php
class CreateProduct extends Component
{
    public string $name = '';
    public float $price = 0;
    public array $formState = [];

    // Reset form setelah submit
    public function save(): void
    {
        // ...
        $this->reset('name', 'price');
    }

    // Or reset all
    public function resetForm(): void
    {
        $this->reset();
    }
}
```

---

## Checklist Membuat Fitur Baru

Gunakan checklist ini untuk setiap fitur baru:

```
Database & Model:
☐ Create migration
☐ Run migration
☐ Create model
☐ Define relationships
☐ Create factory
☐ Create seeder

Business Logic:
☐ Create action(s) untuk CRUD
☐ Implement validation
☐ Implement business rules
☐ Add error handling

UI:
☐ Create Livewire component(s)
☐ Create Blade view(s)
☐ Add Tailwind styling
☐ Test UI interactions

Routing:
☐ Add route(s)
☐ Add middleware if needed
☐ Test route access

Testing:
☐ Write feature tests
☐ Write unit tests
☐ Write database tests
☐ Run all tests: php artisan test --compact

Code Quality:
☐ Run Laravel Pint: vendor/bin/pint
☐ Run PHPStan: vendor/bin/phpstan
☐ Check type hints
☐ Check error handling
```

---

## Perbandingan: Golang vs Laravel

| Aspek                  | Golang Hexagonal                   | Laravel Livewire                               |
| ---------------------- | ---------------------------------- | ---------------------------------------------- |
| **Start**              | Domain Model                       | Database Migration                             |
| **Order**              | Domain → Use Case → Port → Adapter | Migration → Model → Action → Component → Route |
| **Layer Separation**   | Strict (4+ layers)                 | Flexible (3-4 layers)                          |
| **State Management**   | Use Case holds state               | Livewire Component holds state                 |
| **Testing**            | Unit > Integration > E2E           | Unit ≈ Feature > Integration                   |
| **Framework Coupling** | Minimal                            | Moderate (tied to Laravel)                     |
| **Data Access**        | Repository pattern                 | Eloquent ORM                                   |
| **Async**              | Goroutines/Channels                | Job Queues                                     |
| **Learning Curve**     | Steeper                            | Gentler                                        |
| **Development Speed**  | Moderate                           | Fast                                           |

---

## Tips & Best Practices

1. **Start dengan database**: Schema dulu, karena itu foundation

2. **Keep actions small**: 1 action = 1 use case

3. **Use factories heavily**: untuk testing dan seeding

4. **Validate early & often**: client + server validation

5. **Test business logic**: di unit tests bukan feature tests

6. **Use scopes**: untuk query reusability (`.active()`, `.recent()`)

7. **Dispatch events**: untuk decoupled side effects

8. **Soft delete jika perlu**: `use SoftDeletes`

9. **Use type hints everywhere**: PHP 8.4 features

10. **Keep components simple**: split into smaller if growing
