# Examples: E-commerce Platform

This comprehensive example shows how to integrate Laravel OneClickLogin into a complete e-commerce platform with multiple authentication flows.

## Project Structure

Our e-commerce platform has these user types:
- **Customers** - Regular shoppers
- **Vendors** - Store owners who sell products
- **Admins** - Platform administrators

## Database Setup

### User Models

```php
<?php
// app/Models/Customer.php
namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;

class Customer extends Authenticatable
{
    protected $fillable = [
        'name',
        'email',
        'phone',
        'email_verified_at',
    ];
    
    protected $guard = 'customer';
    
    public function orders()
    {
        return $this->hasMany(Order::class);
    }
    
    public function cart()
    {
        return $this->hasOne(Cart::class);
    }
}
```

```php
<?php
// app/Models/Vendor.php
namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;

class Vendor extends Authenticatable
{
    protected $fillable = [
        'name',
        'email',
        'company_name',
        'status',
        'email_verified_at',
    ];
    
    protected $guard = 'vendor';
    
    public function products()
    {
        return $this->hasMany(Product::class);
    }
    
    public function orders()
    {
        return $this->hasManyThrough(Order::class, Product::class);
    }
}
```

### Configuration

```php
<?php
// config/auth.php
return [
    'guards' => [
        'web' => [
            'driver' => 'session',
            'provider' => 'users',
        ],
        'customer' => [
            'driver' => 'session',
            'provider' => 'customers',
        ],
        'vendor' => [
            'driver' => 'session',
            'provider' => 'vendors',
        ],
    ],

    'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => App\Models\User::class,
        ],
        'customers' => [
            'driver' => 'eloquent',
            'model' => App\Models\Customer::class,
        ],
        'vendors' => [
            'driver' => 'eloquent',
            'model' => App\Models\Vendor::class,
        ],
    ],
];
```

## Customer Authentication Flow

### Customer Registration & Login

```php
<?php
// app/Http/Controllers/Customer/AuthController.php
namespace App\Http\Controllers\Customer;

use App\Http\Controllers\Controller;
use App\Models\Customer;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Mail;
use App\Mail\Customer\WelcomeMagicLink;

class AuthController extends Controller
{
    public function showLoginForm()
    {
        return view('customer.auth.login');
    }
    
    public function sendMagicLink(Request $request)
    {
        $request->validate([
            'email' => 'required|email'
        ]);
        
        $customer = Customer::where('email', $request->email)->first();
        
        if (!$customer) {
            // Create new customer account
            $customer = Customer::create([
                'email' => $request->email,
                'name' => $request->input('name', '')
            ]);
            
            $redirectUrl = '/customer/complete-profile';
            $welcomeMessage = 'Welcome! Complete your profile to start shopping.';
        } else {
            $redirectUrl = '/customer/dashboard';
            $welcomeMessage = 'Welcome back! Click to access your account.';
        }
        
        $link = OneClickLogin::for($customer->email)
            ->redirectTo($redirectUrl)
            ->expiresInMinutes(30)
            ->withMeta([
                'user_type' => 'customer',
                'is_new_customer' => !$customer->wasRecentlyCreated,
                'cart_items' => $customer->cart?->items()->count() ?? 0
            ])
            ->withContext([
                'guard' => 'customer',
                'welcome_message' => $welcomeMessage
            ])
            ->generate();
        
        Mail::to($customer->email)->send(new WelcomeMagicLink($link, $customer));
        
        return back()->with('success', 'Magic link sent! Check your email.');
    }
}
```

### Cart Recovery

```php
<?php
// app/Http/Controllers/Customer/CartController.php
namespace App\Http\Controllers\Customer;

use App\Http\Controllers\Controller;
use App\Models\Customer;
use App\Models\Cart;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use App\Mail\Customer\CartRecoveryMail;

class CartController extends Controller
{
    public function sendCartRecoveryLink(Request $request)
    {
        $customer = Customer::where('email', $request->email)->first();
        
        if (!$customer || !$customer->cart || $customer->cart->items->isEmpty()) {
            return response()->json(['error' => 'No cart found'], 404);
        }
        
        $cart = $customer->cart;
        $cartValue = $cart->items->sum(fn($item) => $item->price * $item->quantity);
        
        $link = OneClickLogin::for($customer->email)
            ->redirectTo('/customer/cart')
            ->expiresInHours(48)
            ->withMeta([
                'type' => 'cart_recovery',
                'cart_value' => $cartValue,
                'items_count' => $cart->items->count(),
                'abandoned_at' => $cart->updated_at
            ])
            ->withContext([
                'guard' => 'customer',
                'show_discount' => $cartValue > 100 // Offer discount for high-value carts
            ])
            ->generate();
        
        Mail::to($customer->email)->send(new CartRecoveryMail($link, $cart));
        
        return response()->json(['message' => 'Cart recovery link sent']);
    }
}
```

## Vendor Authentication Flow

### Vendor Invitation System

```php
<?php
// app/Http/Controllers/Admin/VendorController.php
namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Vendor;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use App\Mail\Vendor\InvitationMail;

class VendorController extends Controller
{
    public function inviteVendor(Request $request)
    {
        $request->validate([
            'email' => 'required|email|unique:vendors,email',
            'company_name' => 'required|string|max:255'
        ]);
        
        $vendor = Vendor::create([
            'email' => $request->email,
            'company_name' => $request->company_name,
            'status' => 'pending'
        ]);
        
        $link = OneClickLogin::for($vendor->email)
            ->redirectTo('/vendor/onboarding')
            ->expiresInDays(7)
            ->maxUses(3) // Allow multiple attempts during onboarding
            ->withMeta([
                'type' => 'vendor_invitation',
                'invited_by' => auth()->id(),
                'company_name' => $request->company_name,
                'invitation_date' => now()->toDateString()
            ])
            ->withContext([
                'guard' => 'vendor',
                'vendor_id' => $vendor->id,
                'onboarding_required' => true
            ])
            ->generate();
        
        Mail::to($vendor->email)->send(new InvitationMail($link, $vendor));
        
        return redirect()->back()->with('success', 'Vendor invitation sent successfully');
    }
}
```

### Vendor Dashboard Access

```php
<?php
// app/Http/Controllers/Vendor/AuthController.php
namespace App\Http\Controllers\Vendor;

use App\Http\Controllers\Controller;
use App\Models\Vendor;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use App\Mail\Vendor\DashboardAccessMail;

class AuthController extends Controller
{
    public function sendDashboardLink(Request $request)
    {
        $request->validate([
            'email' => 'required|email|exists:vendors,email'
        ]);
        
        $vendor = Vendor::where('email', $request->email)->first();
        
        if ($vendor->status !== 'active') {
            return back()->withErrors(['email' => 'Vendor account is not active']);
        }
        
        // Check for pending orders
        $pendingOrders = $vendor->orders()->where('status', 'pending')->count();
        $newMessages = $vendor->messages()->where('read_at', null)->count();
        
        $redirectUrl = '/vendor/dashboard';
        if ($pendingOrders > 0) {
            $redirectUrl = '/vendor/orders?filter=pending';
        } elseif ($newMessages > 0) {
            $redirectUrl = '/vendor/messages';
        }
        
        $link = OneClickLogin::for($vendor->email)
            ->redirectTo($redirectUrl)
            ->expiresInMinutes(60)
            ->withMeta([
                'type' => 'vendor_dashboard',
                'pending_orders' => $pendingOrders,
                'new_messages' => $newMessages,
                'last_login' => $vendor->last_login_at
            ])
            ->withContext([
                'guard' => 'vendor',
                'show_notifications' => $pendingOrders > 0 || $newMessages > 0
            ])
            ->generate();
        
        Mail::to($vendor->email)->send(new DashboardAccessMail($link, $vendor));
        
        return back()->with('success', 'Dashboard access link sent');
    }
}
```

## Order Management Integration

### Order Confirmation Links

```php
<?php
// app/Services/OrderService.php
namespace App\Services;

use App\Models\Order;
use App\Models\Customer;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use App\Mail\Customer\OrderConfirmationMail;

class OrderService
{
    public function createOrder(array $orderData): Order
    {
        $order = Order::create($orderData);
        
        // Send order confirmation with magic link
        $this->sendOrderConfirmation($order);
        
        return $order;
    }
    
    public function sendOrderConfirmation(Order $order)
    {
        $customer = $order->customer;
        
        $link = OneClickLogin::for($customer->email)
            ->redirectTo("/customer/orders/{$order->id}")
            ->expiresInDays(30) // Long expiration for order tracking
            ->withMeta([
                'type' => 'order_confirmation',
                'order_id' => $order->id,
                'order_total' => $order->total,
                'order_status' => $order->status
            ])
            ->withContext([
                'guard' => 'customer',
                'order_id' => $order->id,
                'tracking_enabled' => true
            ])
            ->generate();
        
        Mail::to($customer->email)->send(new OrderConfirmationMail($link, $order));
    }
}
```

### Vendor Order Notifications

```php
<?php
// app/Jobs/NotifyVendorNewOrder.php
namespace App\Jobs;

use App\Models\Order;
use App\Models\Vendor;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use App\Mail\Vendor\NewOrderNotification;

class NotifyVendorNewOrder implements ShouldQueue
{
    public function __construct(
        public Order $order,
        public Vendor $vendor
    ) {}
    
    public function handle()
    {
        $link = OneClickLogin::for($this->vendor->email)
            ->redirectTo("/vendor/orders/{$this->order->id}")
            ->expiresInHours(24)
            ->withMeta([
                'type' => 'new_order_notification',
                'order_id' => $this->order->id,
                'customer_name' => $this->order->customer->name,
                'order_value' => $this->order->total,
                'urgency' => $this->order->total > 500 ? 'high' : 'normal'
            ])
            ->withContext([
                'guard' => 'vendor',
                'requires_immediate_action' => true,
                'order_id' => $this->order->id
            ])
            ->generate();
        
        Mail::to($this->vendor->email)->send(new NewOrderNotification($link, $this->order, $this->vendor));
    }
}
```

## Email Templates

### Customer Welcome Email

```php
<?php
// app/Mail/Customer/WelcomeMagicLink.php
namespace App\Mail\Customer;

use Illuminate\Mail\Mailable;
use App\Models\Customer;
use Grazulex\OneClickLogin\Models\MagicLink;

class WelcomeMagicLink extends Mailable
{
    public function __construct(
        public MagicLink $magicLink,
        public Customer $customer
    ) {}
    
    public function build()
    {
        $isNewCustomer = $this->magicLink->meta['is_new_customer'] ?? false;
        $cartItems = $this->magicLink->meta['cart_items'] ?? 0;
        
        return $this->subject($isNewCustomer ? 'Welcome to Our Store!' : 'Welcome Back!')
                    ->view('emails.customer.welcome-magic-link')
                    ->with([
                        'magicUrl' => $this->magicLink->getUrl(),
                        'customerName' => $this->customer->name ?: 'Valued Customer',
                        'isNewCustomer' => $isNewCustomer,
                        'cartItems' => $cartItems,
                        'expiresAt' => $this->magicLink->expires_at
                    ]);
    }
}
```

```html
<!-- resources/views/emails/customer/welcome-magic-link.blade.php -->
<!DOCTYPE html>
<html>
<head>
    <title>{{ $isNewCustomer ? 'Welcome to Our Store!' : 'Welcome Back!' }}</title>
    <style>
        .btn { background: #007bff; color: white; padding: 15px 30px; text-decoration: none; border-radius: 5px; display: inline-block; }
        .cart-info { background: #f8f9fa; padding: 15px; border-radius: 5px; margin: 20px 0; }
    </style>
</head>
<body>
    <h1>{{ $isNewCustomer ? 'Welcome to Our Store!' : 'Welcome Back!' }}</h1>
    
    <p>Hello {{ $customerName }},</p>
    
    @if($isNewCustomer)
        <p>Thank you for joining our store! We're excited to have you as a customer.</p>
        <p>Click the button below to complete your profile and start shopping:</p>
    @else
        <p>Welcome back! We're happy to see you again.</p>
        
        @if($cartItems > 0)
            <div class="cart-info">
                <strong>🛒 You have {{ $cartItems }} item(s) waiting in your cart!</strong>
                <p>Don't miss out on these great products. Complete your purchase today!</p>
            </div>
        @endif
        
        <p>Click the button below to access your account:</p>
    @endif
    
    <a href="{{ $magicUrl }}" class="btn">
        {{ $isNewCustomer ? 'Complete Profile' : 'Access My Account' }}
    </a>
    
    <p><small>This link expires at {{ $expiresAt->format('M j, Y g:i A') }} and can only be used once.</small></p>
    
    <hr>
    <p>Happy shopping!<br>The Store Team</p>
</body>
</html>
```

### Cart Recovery Email

```html
<!-- resources/views/emails/customer/cart-recovery.blade.php -->
<!DOCTYPE html>
<html>
<head>
    <title>Don't Forget Your Cart!</title>
    <style>
        .btn { background: #28a745; color: white; padding: 15px 30px; text-decoration: none; border-radius: 5px; display: inline-block; }
        .cart-summary { background: #f8f9fa; padding: 20px; border-radius: 5px; margin: 20px 0; }
        .discount { background: #fff3cd; padding: 15px; border-radius: 5px; margin: 20px 0; border-left: 4px solid #ffc107; }
    </style>
</head>
<body>
    <h1>Don't Forget Your Cart! 🛒</h1>
    
    <p>Hi {{ $customer->name }},</p>
    
    <p>You left some great items in your cart. Don't let them get away!</p>
    
    <div class="cart-summary">
        <h3>Your Cart Summary:</h3>
        <p><strong>{{ $cartItemsCount }} items</strong> worth <strong>${{ number_format($cartValue, 2) }}</strong></p>
        
        @foreach($cartItems as $item)
            <div style="border-bottom: 1px solid #eee; padding: 10px 0;">
                <strong>{{ $item->product->name }}</strong><br>
                <small>Quantity: {{ $item->quantity }} × ${{ number_format($item->price, 2) }}</small>
            </div>
        @endforeach
    </div>
    
    @if($showDiscount)
        <div class="discount">
            <strong>🎉 Special Offer!</strong><br>
            Complete your purchase now and get <strong>10% off</strong> orders over $100!<br>
            <small>Use code: COMEBACK10</small>
        </div>
    @endif
    
    <a href="{{ $magicUrl }}" class="btn">Complete My Purchase</a>
    
    <p><small>This link expires in 48 hours. Items in your cart are reserved for 7 days.</small></p>
    
    <hr>
    <p>Happy shopping!<br>The Store Team</p>
</body>
</html>
```

## Event Listeners

### Authentication Events

```php
<?php
// app/Listeners/HandleMagicLinkAuthentication.php
namespace App\Listeners;

use Grazulex\OneClickLogin\Events\MagicLinkConsumed;
use Illuminate\Support\Facades\Auth;
use App\Models\Customer;
use App\Models\Vendor;
use App\Models\User;

class HandleMagicLinkAuthentication
{
    public function handle(MagicLinkConsumed $event)
    {
        $link = $event->link;
        $context = $link->context ?? [];
        $guard = $context['guard'] ?? 'web';
        
        // Authenticate user based on guard
        switch ($guard) {
            case 'customer':
                $user = Customer::where('email', $link->email)->first();
                if ($user) {
                    Auth::guard('customer')->login($user);
                    $this->handleCustomerLogin($user, $link);
                }
                break;
                
            case 'vendor':
                $user = Vendor::where('email', $link->email)->first();
                if ($user) {
                    Auth::guard('vendor')->login($user);
                    $this->handleVendorLogin($user, $link);
                }
                break;
                
            default:
                $user = User::where('email', $link->email)->first();
                if ($user) {
                    Auth::login($user);
                }
                break;
        }
        
        // Log successful authentication
        \Log::info('Magic link authentication', [
            'email' => $link->email,
            'guard' => $guard,
            'type' => $link->meta['type'] ?? 'default',
            'ip' => request()->ip()
        ]);
    }
    
    private function handleCustomerLogin(Customer $customer, $link)
    {
        // Update last login
        $customer->update(['last_login_at' => now()]);
        
        // Show welcome message if configured
        if (!empty($link->context['welcome_message'])) {
            session()->flash('welcome_message', $link->context['welcome_message']);
        }
        
        // Handle cart recovery
        if ($link->meta['type'] === 'cart_recovery') {
            session()->flash('cart_recovery', true);
            session()->flash('show_discount', $link->context['show_discount'] ?? false);
        }
    }
    
    private function handleVendorLogin(Vendor $vendor, $link)
    {
        // Update last login
        $vendor->update(['last_login_at' => now()]);
        
        // Show notifications if configured
        if ($link->context['show_notifications'] ?? false) {
            session()->flash('pending_orders', $link->meta['pending_orders'] ?? 0);
            session()->flash('new_messages', $link->meta['new_messages'] ?? 0);
        }
        
        // Handle onboarding
        if ($link->context['onboarding_required'] ?? false) {
            session()->flash('onboarding_required', true);
        }
    }
}
```

## Middleware

### Role-Based Redirects

```php
<?php
// app/Http/Middleware/MagicLinkRedirectMiddleware.php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class MagicLinkRedirectMiddleware
{
    public function handle(Request $request, Closure $next)
    {
        // Check if this is a magic link authentication
        if ($request->has('magic_link_consumed')) {
            $guard = session('magic_link_guard');
            $context = session('magic_link_context', []);
            
            // Handle special redirects based on context
            if (isset($context['onboarding_required']) && $context['onboarding_required']) {
                return redirect()->route($guard . '.onboarding');
            }
            
            if (isset($context['requires_immediate_action']) && $context['requires_immediate_action']) {
                session()->flash('urgent_action_required', true);
            }
        }
        
        return $next($request);
    }
}
```

## Testing

```php
<?php
// tests/Feature/EcommerceMagicLinkTest.php
namespace Tests\Feature;

use Tests\TestCase;
use App\Models\Customer;
use App\Models\Vendor;
use App\Models\Cart;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use Illuminate\Foundation\Testing\RefreshDatabase;

class EcommerceMagicLinkTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_customer_can_login_with_magic_link()
    {
        $customer = Customer::factory()->create();
        
        $link = OneClickLogin::for($customer->email)
            ->redirectTo('/customer/dashboard')
            ->withContext(['guard' => 'customer'])
            ->generate();
        
        $response = $this->get($link->getUrl());
        
        $response->assertRedirect('/customer/dashboard');
        $this->assertAuthenticatedAs($customer, 'customer');
    }
    
    public function test_cart_recovery_link_works()
    {
        $customer = Customer::factory()->create();
        $cart = Cart::factory()->for($customer)->create();
        
        $link = OneClickLogin::for($customer->email)
            ->redirectTo('/customer/cart')
            ->withMeta(['type' => 'cart_recovery'])
            ->withContext(['guard' => 'customer', 'show_discount' => true])
            ->generate();
        
        $response = $this->get($link->getUrl());
        
        $response->assertRedirect('/customer/cart');
        $response->assertSessionHas('cart_recovery', true);
        $response->assertSessionHas('show_discount', true);
    }
    
    public function test_vendor_invitation_link_works()
    {
        $vendor = Vendor::factory()->create(['status' => 'pending']);
        
        $link = OneClickLogin::for($vendor->email)
            ->redirectTo('/vendor/onboarding')
            ->withMeta(['type' => 'vendor_invitation'])
            ->withContext(['guard' => 'vendor', 'onboarding_required' => true])
            ->generate();
        
        $response = $this->get($link->getUrl());
        
        $response->assertRedirect('/vendor/onboarding');
        $this->assertAuthenticatedAs($vendor, 'vendor');
        $response->assertSessionHas('onboarding_required', true);
    }
}
```

This e-commerce example demonstrates:

1. **Multi-guard authentication** with customers, vendors, and admins
2. **Context-aware magic links** that provide different experiences
3. **Cart recovery** functionality to reduce abandonment
4. **Vendor onboarding** system with multi-use links
5. **Order management** integration with automatic notifications
6. **Email templates** with conditional content
7. **Event-driven architecture** for handling different authentication flows
8. **Comprehensive testing** to ensure everything works correctly

The system provides a complete authentication solution that enhances the user experience while maintaining security and flexibility.

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
