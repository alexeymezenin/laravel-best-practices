![Laravel best practices](/images/logo-english.png?raw=true)

You might also want to check out the [real-world Laravel example application](https://github.com/alexeymezenin/laravel-realworld-example-app)

অনুবাদঃ

[Nederlands](https://github.com/Protoqol/Beste-Laravel-Praktijken) (by [Protoqol](https://github.com/Protoqol))

[한국어](https://github.com/xotrs/laravel-best-practices) (by [cherrypick](https://github.com/xotrs))

[日本語](japanese.md) (by [2bo](https://github.com/2bo))

[漢語](chinese.md) (by [xiaoyi](https://github.com/Shiloh520))

[ภาษาไทย](thai.md) (by [kongvut sangkla](https://github.com/kongvut))

[فارسی](persian.md) (by [amirhossein baghaie](https://github.com/ohmydevops))

[Português](https://github.com/jonaselan/laravel-best-practices) (by [jonaselan](https://github.com/jonaselan))

[Українська](ukrainian.md) (by [Tenevyk](https://github.com/tenevyk))

[Русский](russian.md)

[Tiếng Việt](https://chungnguyen.xyz/posts/code-laravel-lam-sao-cho-chuan) (by [Chung Nguyễn](https://github.com/nguyentranchung))

[Español](spanish.md) (by [César Escudero](https://github.com/cedaesca))

[Français](french.md) (by [Mikayil S.](https://github.com/mikayilsrt))

[Polski](polish.md) (by [Karol Pietruszka](https://github.com/pietrushek))

[Türkçe](turkish.md) (by [Burak](https://github.com/ikidnapmyself))

[Deutsch](german.md) (by [Sujal Patel](https://github.com/sujalpatel2209))

[Italiana](italian.md) (by [Sujal Patel](https://github.com/sujalpatel2209))

[বাংলা](bangla.md) (by [Anowar Hossain](https://github.com/AnowarCST))

[العربية](arabic.md) (by [ahmedsaoud31](https://github.com/ahmedsaoud31))

[اردو](urdu.md) (by [RizwanAshraf1](https://github.com/RizwanAshraf1))

[![Laravel example app](/images/laravel-real-world-banner.png?raw=true)](https://github.com/alexeymezenin/laravel-realworld-example-app)

## সূচীপত্র

[সিঙ্গেল রেসপনসিবিলিটি প্রিন্সিপল (একক দায়িত্ব নীতি)](#সিঙ্গেল-রেসপনসিবিলিটি-প্রিন্সিপল-একক-দায়িত্ব-নীতি)
[ফ্যাট মডেল, স্কিনি কন্ট্রোলার](#ফ্যাট-মডেল-স্কিনি-কন্ট্রোলার)
[ভ্যালিডেশন](#ভ্যালিডেশন)
[বিজনেস লজিক সার্ভিস ক্লাসে রাখুন](#বিজনেস-লজিক-সার্ভিস-ক্লাসে-রাখুন)
[একই কাজ বারবার করবেন না (DRY)](#একই-কাজ-বারবার-করবেন-না-dry)
[Eloquent ব্যবহার করুন (Query Builder/Raw SQL এর বদলে)](#eloquent-ব্যবহার-করুন-query-builderraw-sql-এর-বদলে)
[Mass Assignment (সমষ্টিগত এসাইনমেন্ট)](#mass-assignment-সমষ্টিগত-এসাইনমেন্ট)
[Blade-এ কুয়েরি লিখবেন না (N+1 সমস্যা)](#blade-এ-কুয়েরি-লিখবেন-না-n1-সমস্যা)
[ডেটা-হেভি কাজে chunk ব্যবহার](#ডেটা-হেভি-কাজে-chunk-ব্যবহার)
[কোডে কমেন্টের চেয়ে নামকরণ বেশি গুরুত্বপূর্ণ](#কোডে-কমেন্টের-চেয়ে-নামকরণ-বেশি-গুরুত্বপূর্ণ)
[Blade-এ JS/CSS ইঞ্জেক্ট করবেন না এবং PHP ক্লাসে HTML লিখবেন না](#blade-এ-jscss-ইঞ্জেক্ট-করবেন-না-এবং-php-ক্লাসে-html-লিখবেন-না)
[সরাসরি লেখা থেকে config, language, constant ফাইল ব্যবহার করুন](#সরাসরি-লেখা-থেকে-config-language-constant-ফাইল-ব্যবহার-করুন)
[কমিউনিটিতে প্রচলিত মানসম্মত লারাভেলের টুলস গুলো ব্যবহার করুন](#কমিউনিটিতে-প্রচলিত-মানসম্মত-লারাভেলের-টুলস-গুলো-ব্যবহার-করুন)
[লারাভেল নেমিং কনভেনশন অনুসরণ করুন](#লারাভেল-নেমিং-কনভেনশন-অনুসরণ-করুন)
[সহজ ও সংক্ষিপ্ত সিনট্যাক্স ব্যবহার করুন](#সহজ-ও-সংক্ষিপ্ত-সিনট্যাক্স-ব্যবহার-করুন)
[নতুন ক্লাস তৈরির বদলে IoC/Service container ব্যবহার করুন](#নতুন-ক্লাস-তৈরির-বদলে-ioc-service-container-facade-ব্যবহার-করুন)
[`.env` ফাইল সরাসরি ব্যবহার করবেন না](#env-ফাইল-সরাসরি-ব্যবহার-করবেন-না)
[তারিখ standard format-এ রাখুন (accessor/mutator ব্যবহার করুন)](#তারিখ-standard-formatএ-রাখুন-accessormutator-ব্যবহার-করুন)
[অন্যান্য ভালো অনুশীলন](#অন্যান্য-ভালো-অনুশীলন)

### **সিঙ্গেল রেস্পন্সিবিলিটি প্রিন্সিপল বা একক দায়িত্ব নীতি**

একটা ক্লাস এবং একটা মেথডের একটা করে কাজ/দায়িত্ব হওয়া উচিৎ।

খারাপঃ

```php
public function getFullNameAttribute(): string
{
    if (auth()->user() && auth()->user()->hasRole('client') && auth()->user()->isVerified()) {
        return 'Mr. ' . $this->first_name . ' ' . $this->middle_name . ' ' . $this->last_name;
    } else {
        return $this->first_name[0] . '. ' . $this->last_name;
    }
}
```

ভালোঃ

```php
public function getFullNameAttribute(): string
{
    return $this->isVerifiedClient() ? $this->getFullNameLong() : $this->getFullNameShort();
}

public function isVerifiedClient(): bool
{
    return auth()->user() && auth()->user()->hasRole('client') && auth()->user()->isVerified();
}

public function getFullNameLong(): string
{
    return 'Mr. ' . $this->first_name . ' ' . $this->middle_name . ' ' . $this->last_name;
}

public function getFullNameShort(): string
{
    return $this->first_name[0] . '. ' . $this->last_name;
}
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **ফ্যাট মডেল, স্কিনি কন্ট্রোলার**

সবগুলো ডাটাবেস লজিক Eloquent মডেলে অথবা Repository ক্লাসে থাকা উচিৎ, আপনি যদি Query Builder অথবা raw SQL queries ব্যবহার করেন।

খারাপঃ

```php
public function index()
{
    $clients = Client::verified()
        ->with(['orders' => function ($q) {
            $q->where('created_at', '>', Carbon::today()->subWeek());
        }])
        ->get();

    return view('index', ['clients' => $clients]);
}
```

ভালোঃ

```php
public function index()
{
    return view('index', ['clients' => $this->client->getWithNewOrders()]);
}

class Client extends Model
{
    public function getWithNewOrders()
    {
        return $this->verified()
            ->with(['orders' => function ($q) {
                $q->where('created_at', '>', Carbon::today()->subWeek());
            }])
            ->get();
    }
}
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **ভ্যালিডেশন**

ভ্যালিডেশন কোড গুলো Controller থেকে Request class এ সরিয়ে ফেলুন।

খারাপঃ

```php
public function store(Request $request)
{
    $request->validate([
        'title' => 'required|unique:posts|max:255',
        'body' => 'required',
        'publish_at' => 'nullable|date',
    ]);

    ...
}
```

ভালোঃ

```php
public function store(PostRequest $request)
{
    ...
}

class PostRequest extends Request
{
    public function rules()
    {
        return [
            'title' => 'required|unique:posts|max:255',
            'body' => 'required',
            'publish_at' => 'nullable|date',
        ];
    }
}
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **বিজনেস লজিক সার্ভিস ক্লাসে রাখুন**

একটা কন্ট্রোলারের একটাই কাজ হওয়া উচিৎ। তাই বিজনেস লজিক গুলো কন্ট্রোলার থেকে সার্ভিস ক্লাসে সরিয়ে ফেলুন।

খারাপঃ

```php
public function store(Request $request)
{
    if ($request->hasFile('image')) {
        $request->file('image')->move(public_path('images') . 'temp');
    }
    
    ...
}
```

ভালোঃ

```php
public function store(Request $request)
{
    $this->articleService->handleUploadedImage($request->file('image'));

    ...
}

class ArticleService
{
    public function handleUploadedImage($image)
    {
        if (!is_null($image)) {
            $image->move(public_path('images') . 'temp');
        }
    }
}
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **একই কাজ বারবার করবেন না। (DRY)**

কোডের পুনঃব্যবহার নিশ্চিত করুন। বার বার লেখার থেকে SRP আপনাকে সাহায্য করবে। সাথে Blade টেম্পলেট, Eloquent স্কোপ ইত্যাদির পুনঃব্যবহার করুন।

খারাপঃ

```php
public function getActive()
{
    return $this->where('verified', 1)->whereNotNull('deleted_at')->get();
}

public function getArticles()
{
    return $this->whereHas('user', function ($q) {
            $q->where('verified', 1)->whereNotNull('deleted_at');
        })->get();
}
```

ভালোঃ

```php
public function scopeActive($q)
{
    return $q->where('verified', 1)->whereNotNull('deleted_at');
}

public function getActive()
{
    return $this->active()->get();
}

public function getArticles()
{
    return $this->whereHas('user', function ($q) {
            $q->active();
        })->get();
}
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **Eloquent ব্যবহার করুন (Query Builder/Raw SQL এর বদলে)**

Eloquent আপনাকে পাঠযোগ্য এবং রক্ষণাবেক্ষণযোগ্য কোড করতে সাহায্য করবে। এছাড়াও, Eloquent এর বেশ কিছু বিল্ট-ইন টুলস আছে যেমনঃ soft deletes, events, scopes ইত্যাদি।

খারাপঃ

```sql
SELECT *
FROM `articles`
WHERE EXISTS (SELECT *
              FROM `users`
              WHERE `articles`.`user_id` = `users`.`id`
              AND EXISTS (SELECT *
                          FROM `profiles`
                          WHERE `profiles`.`user_id` = `users`.`id`) 
              AND `users`.`deleted_at` IS NULL)
AND `verified` = '1'
AND `active` = '1'
ORDER BY `created_at` DESC
```

ভালোঃ

```php
Article::has('user.profile')->verified()->latest()->get();
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **Mass Assignment (সমষ্টিগত এসাইনমেন্ট)**

খারাপঃ

```php
$article = new Article;
$article->title = $request->title;
$article->content = $request->content;
$article->verified = $request->verified;

// Add category to article
$article->category_id = $category->id;
$article->save();
```

ভালোঃ

```php
$category->article()->create($request->validated());
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **Blade-এ কুয়েরি লিখবেন না (N+1 সমস্যা)**

খারাপ (১০০ জন ইউজারের জন্য, ১০১ টা DB queries এক্সিকিউট হবে):

```blade
@foreach (User::all() as $user)
    {{ $user->profile->name }}
@endforeach
```

ভালো (১০০ জন ইউজারের জন্য, ২ টা DB queries এক্সিকিউট হবে)-ঃ 

```php
$users = User::with('profile')->get();

@foreach ($users as $user)
    {{ $user->profile->name }}
@endforeach
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **ডেটা-হেভি কাজে chunk ব্যবহার**
chunk ব্যবহার করলে বড় ডাটা efficientভাবে প্রসেস হয়।

খারাপঃ
```php
$users = $this->get();

foreach ($users as $user) {
    ...
}
```
ভালোঃ

```php
$this->chunk(500, function ($users) {
    foreach ($users as $user) {
        ...
    }
});
```

### **কোডে কমেন্টের চেয়ে নামকরণ বেশি গুরুত্বপূর্ণ**
কোডে মন্তব্য লিখতে সমস্যা নাই, কিন্তু মেথডের নামকরণ এবং ভেরিয়েবলের নামকরণ, মন্তব্য থেকে বেশি গুরুত্বপুর্ণ।

খারাপঃ

```php
if (count((array) $builder->getQuery()->joins) > 0)
```

তুলনামূলক ভালোঃ

```php
// Determine if there are any joins.
if (count((array) $builder->getQuery()->joins) > 0)
```

ভালোঃ

```php
if ($this->hasJoins())
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **Blade-এ JS/CSS ইঞ্জেক্ট করবেন না এবং PHP ক্লাসে HTML লিখবেন না**

খারাপঃ

```javascript
let article = `{{ json_encode($article) }}`;
```

তুলনামূলক ভালোঃ

```php
<input id="article" type="hidden" value='@json($article)'>

Or

<button class="js-fav-article" data-article='@json($article)'>{{ $article->name }}<button>
```

Javascript ফাইলের এর মধ্যেঃ

```javascript
let article = $('#article').val();
```

সবচেয়ে ভালো হয় আলাদা ভাবে PHP থেকে JS প্যাকেজে ডাটা ট্র্যান্সফার করা।

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **সরাসরি লেখা থেকে config, language, constant ফাইল ব্যবহার করুন**

খারাপঃ

```php
public function isNormal()
{
    return $article->type === 'normal';
}

return back()->with('message', 'Your article has been added!');
```

ভালোঃ

```php
public function isNormal()
{
    return $article->type === Article::TYPE_NORMAL;
}

return back()->with('message', __('app.article_added'));
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **কমিউনিটিতে প্রচলিত মানসম্মত লারাভেলের টুলস গুলো ব্যবহার করুন**

অন্যকোন থার্ডপার্টি packages বা tools ব্যবহার করা থেকে লারাভেলের নিজস্ব ফাংশনালিটি এবং কমিউনিটি প্যাকেজ ব্যবহার করা ভাল। ভবিষ্যতে কোন ডেভেলপার আপনার প্রজেক্টে কাজ করতে গেলে তাকে টুলস গুলো শিখে নেয়া লাগবে। এছাড়াও, থার্ডপার্টি packages বা tools ব্যবহার করলে লারাভেল কমিউনিটি থেকে সাপোর্ট পাওয়ার সম্ভাবনা কম। আপনার ক্লায়েন্ট কে সেটার জন্য অর্থ খরচ করাবেন না।

কাজ | স্ট্যান্ডার্ড টুলস | থার্ডপার্টি টুলস
------------ | ------------- | -------------
Authorization | Policies | Entrust, Sentinel and other packages
Compiling assets | Laravel Mix, Vite | Grunt, Gulp, 3rd party packages
Development Environment | Laravel Sail, Homestead | Docker
Deployment | Laravel Forge | Deployer and other solutions
Unit testing | PHPUnit, Mockery | Phpspec, Pest
Browser testing | Laravel Dusk | Codeception
DB | Eloquent | SQL, Doctrine
Templates | Blade | Twig
Working with data | Laravel collections | Arrays
Form validation | Request classes | 3rd party packages, validation in controller
Authentication | Built-in | 3rd party packages, your own solution
API authentication | Laravel Passport, Laravel Sanctum | 3rd party JWT and OAuth packages
Creating API | Built-in | Dingo API and similar packages
Working with DB structure | Migrations | Working with DB structure directly
Localization | Built-in | 3rd party packages
Realtime user interfaces | Laravel Echo, Pusher | 3rd party packages and working with WebSockets directly
Generating testing data | Seeder classes, Model Factories, Faker | Creating testing data manually
Task scheduling | Laravel Task Scheduler | Scripts and 3rd party packages
DB | MySQL, PostgreSQL, SQLite, SQL Server | MongoDB

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **লারাভেল নেমিং কনভেনশন অনুসরণ করুন**

[PSR standards](https://www.php-fig.org/psr/psr-12/) অনুসরণ করুন।

এছাড়াও, লারাভেল কমিউনিটি কর্তৃক স্বীকৃত নামকরণের রীতি(নেমিং কনভেনশন) অনুসরণ করা যায়ঃ

কি | কিভাবে | ভাল | খারাপ
------------ | ------------- | ------------- | -------------
Controller | singular | ArticleController | ~~ArticlesController~~
Route | plural | articles/1 | ~~article/1~~
Route name | snake_case with dot notation | users.show_active | ~~users.show-active, show-active-users~~
Model | singular | User | ~~Users~~
hasOne or belongsTo relationship | singular | articleComment | ~~articleComments, article_comment~~
All other relationships | plural | articleComments | ~~articleComment, article_comments~~
Table | plural | article_comments | ~~article_comment, articleComments~~
Pivot table | singular model names in alphabetical order | article_user | ~~user_article, articles_users~~
Table column | snake_case without model name | meta_title | ~~MetaTitle; article_meta_title~~
Model property | snake_case | $model->created_at | ~~$model->createdAt~~
Foreign key | singular model name with _id suffix | article_id | ~~ArticleId, id_article, articles_id~~
Primary key | - | id | ~~custom_id~~
Migration | - | 2017_01_01_000000_create_articles_table | ~~2017_01_01_000000_articles~~
Method | camelCase | getAll | ~~get_all~~
Method in resource controller | [table](https://laravel.com/docs/master/controllers#resource-controllers) | store | ~~saveArticle~~
Method in test class | camelCase | testGuestCannotSeeArticle | ~~test_guest_cannot_see_article~~
Variable | camelCase | $articlesWithAuthor | ~~$articles_with_author~~
Collection | descriptive, plural | $activeUsers = User::active()->get() | ~~$active, $data~~
Object | descriptive, singular | $activeUser = User::active()->first() | ~~$users, $obj~~
Config and language files index | snake_case | articles_enabled | ~~ArticlesEnabled; articles-enabled~~
View | kebab-case | show-filtered.blade.php | ~~showFiltered.blade.php, show_filtered.blade.php~~
Config | snake_case | google_calendar.php | ~~googleCalendar.php, google-calendar.php~~
Contract (interface) | adjective or noun | AuthenticationInterface | ~~Authenticatable, IAuthentication~~
Trait | adjective | Notifiable | ~~NotificationTrait~~
Trait [(PSR)](https://www.php-fig.org/bylaws/psr-naming-conventions/) | adjective | NotifiableTrait | ~~Notification~~
Enum | singular | UserType | ~~UserTypes~~, ~~UserTypeEnum~~
FormRequest | singular | UpdateUserRequest | ~~UpdateUserFormRequest~~, ~~UserFormRequest~~, ~~UserRequest~~
Seeder | singular | UserSeeder | ~~UsersSeeder~~

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **সহজ ও সংক্ষিপ্ত সিনট্যাক্স ব্যবহার করুন**

খারাপঃ

```php
$request->session()->get('cart');
$request->input('name');
```

ভালোঃ

```php
session('cart');
$request->name;
```

আরো উদাহরণঃ

সাধারণ সিনটেক্স | সংক্ষিপ্ত এবং আরো সহজে পাঠযোগ্য সিনটেক্স
------------ | -------------
`Session::get('cart')` | `session('cart')`
`$request->session()->get('cart')` | `session('cart')`
`Session::put('cart', $data)` | `session(['cart' => $data])`
`$request->input('name'), Request::get('name')` | `$request->name, request('name')`
`return Redirect::back()` | `return back()`
`is_null($object->relation) ? null : $object->relation->id` | `optional($object->relation)->id`
`return view('index')->with('title', $title)->with('client', $client)` | `return view('index', compact('title', 'client'))`
`$request->has('value') ? $request->value : 'default';` | `$request->get('value', 'default')`
`Carbon::now(), Carbon::today()` | `now(), today()`
`App::make('Class')` | `app('Class')`
`->where('column', '=', 1)` | `->where('column', 1)`
`->orderBy('created_at', 'desc')` | `->latest()`
`->orderBy('age', 'desc')` | `->latest('age')`
`->orderBy('created_at', 'asc')` | `->oldest()`
`->select('id', 'name')->get()` | `->get(['id', 'name'])`
`->first()->name` | `->value('name')`

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **নতুন ক্লাস তৈরির বদলে IoC/Service container ব্যবহার করুন**

নতুন ক্লাসের সিনট্যাক্স ক্লাস গুলোকে টাইট কাপলিং করে এবং টেস্টিং জটিল করে। এর থেকে ভালো IoC অথবা Service container ব্যবহার করা।

খারাপঃ

```php
$user = new User;
$user->create($request->validated());
```

ভালোঃ

```php
public function __construct(User $user)
{
    $this->user = $user;
}

...

$this->user->create($request->validated());
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **`.env` ফাইল সরাসরি ব্যবহার করবেন না**

বরং ডাটা গুলোকে কনফিগ ফাইলের মধ্যে রাখুন এবং `config()` হেল্পার ফাংশন ব্যবহার করে আপনার এপ্লিকেশনে ব্যবহার করুন।

খারাপঃ

```php
$apiKey = env('API_KEY');
```

ভালোঃ

```php
// config/api.php
'key' => env('API_KEY'),

// Use the data
$apiKey = config('api.key');
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **তারিখ standard format-এ রাখুন (accessor/mutator ব্যবহার করুন)**

খারাপঃ

```php
{{ Carbon::createFromFormat('Y-d-m H-i', $object->ordered_at)->toDateString() }}
{{ Carbon::createFromFormat('Y-d-m H-i', $object->ordered_at)->format('m-d') }}
```

ভালোঃ

```php
// Model
protected $casts = [
    'ordered_at' => 'datetime',
];

public function getSomeDateAttribute($date)
{
    return $date->format('m-d');
}

// View
{{ $object->ordered_at->toDateString() }}
{{ $object->ordered_at->some_date }}
```

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)

### **অন্যান্য ভাল অনুশীলন**

Laravel বা অনুরূপ ফ্রেমওয়ার্কের (যেমন RoR, Django) সাথে অসামঞ্জস্যপূর্ণ প্যাটার্ন বা টুল ব্যবহার থেকে বিরত থাকুন। যদি আপনি Symfony (বা Spring)-স্টাইল অ্যাপ ডেভেলপমেন্ট বেশি পছন্দ করেন, তাহলে সেই ফ্রেমওয়ার্কই ব্যবহার করা উত্তম।

Routes ফাইলে কখনো কোনো লজিক রাখবেন না।

Blade টেমপ্লেটে ভ্যানিলা PHP কোডের ব্যবহার যতটা সম্ভব কমিয়ে দিন।

টেস্টিংয়ের জন্য ইন-মেমোরি ডাটাবেজ ব্যবহার করুন।

ফ্রেমওয়ার্কের স্ট্যান্ডার্ড ফিচারগুলো ওভাররাইড করবেন না। এগুলো করলে ভবিষ্যতে ফ্রেমওয়ার্ক আপডেট এবং অন্যান্য বিষয় নিয়ে নানা সমস্যা তৈরি হতে পারে।

যেখানে সম্ভব আধুনিক PHP সিনট্যাক্স ব্যবহার করুন, তবে অবশ্যই পাঠযোগ্যতাকে অগ্রাধিকার দিন।

View Composer বা অনুরূপ টুলগুলো ব্যবহার করা এড়িয়ে চলুন—যদি না আপনি সেগুলো ঠিকভাবে কীভাবে ব্যবহার করতে হয় ভালোভাবে জানেন। বেশিরভাগ ক্ষেত্রেই সমস্যার আরও ভালো, সহজ এবং পরিষ্কার সমাধান থাকে।

[🔝 সূচীপত্রে ফিরে যান](#সূচীপত্র)
