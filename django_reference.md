# Django 0 dan Professional Darajagacha To'liq Qo'llanma

**Versiya:** Django 5.2 (LTS - Long Term Support)
**Python versiyasi:** 3.10, 3.11, 3.12, 3.13, 3.14

---

## MUNDARIJA

1. [Kirish va O'rnatish](#1-kirish-va-ornatish)
2. [Model Layer (Ma'lumotlar Bazasi Qatlami)](#2-model-layer)
3. [View Layer (Ko'rinish Qatlami)](#3-view-layer)
4. [Template Layer (Shablon Qatlami)](#4-template-layer)
5. [Forms (Formalar)](#5-forms)
6. [Admin Interfeysi](#6-admin-interfeysi)
7. [Autentifikatsiya va Ruxsatlar](#7-autentifikatsiya-va-ruxsatlar)
8. [Migrations (Ko'chirishlar)](#8-migrations)
9. [ORM - QuerySet API](#9-orm-queryset-api)
10. [Middleware](#10-middleware)
11. [Signals (Signallar)](#11-signals)
12. [Caching (Keshlash)](#12-caching)
13. [Testing (Testlash)](#13-testing)
14. [Xavfsizlik](#14-xavfsizlik)
15. [Internationalization (i18n)](#15-internationalization)
16. [Asinxron Qo'llab-quvvatlash](#16-asinxron-qollab-quvvatlash)
17. [Performance Optimizatsiya](#17-performance-optimizatsiya)
18. [GeoDjango (Geografik Framework)](#18-geodjango)
19. [Django REST Framework (qisqacha)](#19-django-rest-framework)
20. [Productionga Tayyorlash](#20-productionga-tayyorlash)

---

## 1. KIRISH VA O'RNATISH

### Django nima?

Django — Python tilida yozilgan yuqori darajadagi web-framework bo'lib, "batteries-included" (barcha kerakli vositalar o'rnatilgan) tamoyiliga asoslangan. U tez va toza kod yozishga, shuningdek, murakkab ma'lumotlar bazasi bilan ishlashga yordam beradi.

### O'rnatish

```bash
# Virtual muhit yaratish
python -m venv myenv
source myenv/bin/activate  # Linux/Mac
# yoki
myenv\Scripts\activate  # Windows

# Django o'rnatish
pip install django==5.2

# Loyiha yaratish
django-admin startproject myproject
cd myproject

# Ilova yaratish
python manage.py startapp myapp
```

### Loyiha tuzilishi

```
myproject/
├── manage.py          # Django buyruqlari uchun asosiy fayl
├── myproject/
│   ├── __init__.py
│   ├── settings.py    # Loyiha sozlamalari
│   ├── urls.py        # URL marshrutizatsiyasi
│   ├── asgi.py        # ASGI (asinxron) konfiguratsiyasi
│   └── wsgi.py        # WSGI konfiguratsiyasi
└── myapp/
    ├── __init__.py
    ├── admin.py       # Admin interfeysi sozlamalari
    ├── apps.py        # Ilova konfiguratsiyasi
    ├── models.py      # Ma'lumotlar modellari
    ├── tests.py       # Testlar
    ├── views.py       # Ko'rinishlar (logika)
    └── migrations/    # Migratsiya fayllari
```

---

## 2. MODEL LAYER

**Inglizcha:** The model layer is Django's Object-Relational Mapping (ORM) system that allows you to define your data structure using Python classes and automatically creates the corresponding database tables.

**O'zbekcha:** Model qatlami — bu Django ORM (Object-Relational Mapping) tizimi bo'lib, ma'lumotlar tuzilmasini Python klasslari orqali aniqlash va avtomatik ravishda ma'lumotlar bazasi jadvallarini yaratish imkonini beradi.

### Asosiy Model Yaratish

```python
from django.db import models

class Category(models.Model):
    """Kategoriya modeli"""
    name = models.CharField(max_length=100, unique=True, db_index=True)
    slug = models.SlugField(max_length=100, unique=True)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        verbose_name = "Kategoriya"
        verbose_name_plural = "Kategoriyalar"
        ordering = ['name']
        indexes = [
            models.Index(fields=['name']),
            models.Index(fields=['-created_at']),
        ]

    def __str__(self):
        return self.name

    def get_absolute_url(self):
        from django.urls import reverse
        return reverse('category_detail', args=[self.slug])

class Product(models.Model):
    """Mahsulot modeli"""
    class Status(models.TextChoices):
        DRAFT = 'draft', 'Qoralama'
        PUBLISHED = 'published', 'E'lon qilingan'
        ARCHIVED = 'archived', 'Arxivlangan'

    name = models.CharField(max_length=200, db_index=True)
    slug = models.SlugField(max_length=200, unique=True)
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        related_name='products',
        related_query_name='product'
    )
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.PositiveIntegerField(default=0)
    description = models.TextField()
    image = models.ImageField(upload_to='products/%Y/%m/%d/', blank=True, null=True)
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.DRAFT)
    is_featured = models.BooleanField(default=False)
    tags = models.ManyToManyField('Tag', blank=True, related_name='products')
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        indexes = [
            models.Index(fields=['category', 'status']),
            models.Index(fields=['-created_at']),
        ]

    def __str__(self):
        return self.name

    @property
    def in_stock(self):
        return self.stock > 0

class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(max_length=50, unique=True)

    def __str__(self):
        return self.name
```

### Field Turlari (Field Types)

| Field                       | Tavsif                              | Maxsus Parametrlar                |
| --------------------------- | ----------------------------------- | --------------------------------- |
| `AutoField`                 | Avtomatik o'suvchi butun son        | —                                 |
| `BigAutoField`              | Katta avtomatik o'suvchi butun son  | —                                 |
| `SmallAutoField`            | Kichik avtomatik o'suvchi butun son | —                                 |
| `IntegerField`              | Butun son                           | —                                 |
| `BigIntegerField`           | Katta butun son                     | —                                 |
| `SmallIntegerField`         | Kichik butun son                    | —                                 |
| `PositiveIntegerField`      | Musbat butun son                    | —                                 |
| `PositiveBigIntegerField`   | Katta musbat butun son              | —                                 |
| `PositiveSmallIntegerField` | Kichik musbat butun son             | —                                 |
| `FloatField`                | O'nlik son (float)                  | —                                 |
| `DecimalField`              | Aniq o'nlik son                     | `max_digits`, `decimal_places`    |
| `CharField`                 | Matn (cheklangan uzunlik)           | `max_length`                      |
| `TextField`                 | Uzun matn                           | —                                 |
| `SlugField`                 | URL uchun slug                      | —                                 |
| `URLField`                  | URL manzili                         | —                                 |
| `EmailField`                | Elektron pochta                     | —                                 |
| `DateField`                 | Sana                                | `auto_now`, `auto_now_add`        |
| `DateTimeField`             | Sana va vaqt                        | `auto_now`, `auto_now_add`        |
| `TimeField`                 | Vaqt                                | `auto_now`, `auto_now_add`        |
| `DurationField`             | Vaqt oralig'i                       | —                                 |
| `BooleanField`              | Mantiqiy qiymat                     | —                                 |
| `BinaryField`               | Ikkilik ma'lumot                    | —                                 |
| `UUIDField`                 | UUID (universal unique identifier)  | —                                 |
| `GenericIPAddressField`     | IP manzili                          | `protocol`, `unpack_ipv4`         |
| `FilePathField`             | Fayl yo'li                          | `path`, `match`, `recursive`      |
| `JSONField`                 | JSON ma'lumotlar                    | `encoder`, `decoder`              |
| `ForeignKey`                | Bir ko'p munosabat                  | `to`, `on_delete`, `related_name` |
| `OneToOneField`             | Bir bir munosabat                   | `to`, `on_delete`, `related_name` |
| `ManyToManyField`           | Ko'p ko'p munosabat                 | `to`, `through`, `symmetrical`    |

### on_delete Variantlari

| Variant              | Tavsif                                                       |
| -------------------- | ------------------------------------------------------------ |
| `models.CASCADE`     | Bog'liq obyektlarni o'chirish                                |
| `models.PROTECT`     | O'chirishni oldini olish                                     |
| `models.RESTRICT`    | PROTECTga o'xshash, lekin kaskadli o'chirishga ruxsat beradi |
| `models.SET_NULL`    | FKni NULL ga o'rnatish (`null=True` kerak)                   |
| `models.SET_DEFAULT` | FKni default qiymatga o'rnatish                              |
| `models.SET(value)`  | FKni berilgan qiymatga o'rnatish                             |
| `models.DO_NOTHING`  | Hech narsa qilmaslik                                         |

### Model Metodlari

```python
class Product(models.Model):
    # ... fieldlar ...

    def save(self, *args, **kwargs):
        """Saqlashdan oldin qo'shimcha logika"""
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

    def delete(self, using=None, keep_parents=False):
        """O'chirishdan oldin qo'shimcha logika"""
        # O'chirishdan oldin bajariladigan amallar
        super().delete(using=using, keep_parents=keep_parents)

    def clean(self):
        """Validatsiya uchun"""
        from django.core.exceptions import ValidationError
        if self.price < 0:
            raise ValidationError({'price': 'Narx manfiy bo\'lishi mumkin emas'})

    def get_absolute_url(self):
        """Obyekt URL manzilini qaytarish"""
        from django.urls import reverse
        return reverse('product_detail', kwargs={'slug': self.slug})
```

### Model Options (Meta)

```python
class Product(models.Model):
    # ... fieldlar ...

    class Meta:
        db_table = 'shop_products'  # Jadval nomi
        ordering = ['-created_at']   # Default saralash
        verbose_name = 'Mahsulot'
        verbose_name_plural = 'Mahsulotlar'
        unique_together = [['name', 'category']]  # Unique constraint
        indexes = [
            models.Index(fields=['category', 'price']),
            models.Index(fields=['-created_at']),
        ]
        constraints = [
            models.CheckConstraint(
                check=models.Q(price__gte=0),
                name='price_positive'
            )
        ]
```

---

## 3. VIEW LAYER

**Inglizcha:** Views handle the logic of processing HTTP requests and returning HTTP responses. They act as the bridge between models and templates.

**O'zbekcha:** Viewlar HTTP so'rovlarini qayta ishlash va HTTP javoblarini qaytarish logikasini boshqaradi. Ular modellar va shablonlar o'rtasida ko'prik vazifasini bajaradi.

### Function-Based Views (FBV) - Funksiya Asosidagi Viewlar

```python
from django.shortcuts import render, get_object_or_404, redirect
from django.http import HttpResponse, JsonResponse
from django.contrib.auth.decorators import login_required
from django.core.paginator import Paginator
from django.db.models import Q
from .models import Product, Category
from .forms import ProductForm

def product_list(request):
    """Barcha mahsulotlar ro'yxati"""
    products = Product.objects.select_related('category').all()

    # Qidiruv
    query = request.GET.get('q')
    if query:
        products = products.filter(
            Q(name__icontains=query) |
            Q(description__icontains=query)
        )

    # Paginatsiya
    paginator = Paginator(products, 20)
    page_number = request.GET.get('page')
    page_obj = paginator.get_page(page_number)

    context = {
        'products': page_obj,
        'query': query,
    }
    return render(request, 'shop/product_list.html', context)

def product_detail(request, slug):
    """Mahsulot detallari"""
    product = get_object_or_404(Product, slug=slug, status='published')
    related_products = Product.objects.filter(
        category=product.category,
        status='published'
    ).exclude(id=product.id)[:8]

    context = {
        'product': product,
        'related_products': related_products,
    }
    return render(request, 'shop/product_detail.html', context)

@login_required
def product_create(request):
    """Yangi mahsulot yaratish (faqat login qilganlar uchun)"""
    if request.method == 'POST':
        form = ProductForm(request.POST, request.FILES)
        if form.is_valid():
            product = form.save(commit=False)
            product.created_by = request.user
            product.save()
            form.save_m2m()  # ManyToMany uchun
            return redirect('product_detail', slug=product.slug)
    else:
        form = ProductForm()

    return render(request, 'shop/product_form.html', {'form': form})

# JSON API
def product_api(request):
    """Mahsulotlarni JSON formatda qaytarish"""
    products = Product.objects.filter(status='published').values(
        'id', 'name', 'slug', 'price', 'category__name'
    )
    return JsonResponse(list(products), safe=False)

# Fayl yuklab berish
def download_file(request, file_id):
    """Fayl yuklab berish"""
    file_obj = get_object_or_404(ProductFile, id=file_id)
    response = HttpResponse(file_obj.file.read(), content_type='application/octet-stream')
    response['Content-Disposition'] = f'attachment; filename="{file_obj.file.name}"'
    return response
```

### Class-Based Views (CBV) - Klass Asosidagi Viewlar

```python
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.urls import reverse_lazy
from django.db.models import Q
from .models import Product, Category
from .forms import ProductForm

class ProductListView(ListView):
    """Mahsulotlar ro'yxati (ListView)"""
    model = Product
    template_name = 'shop/product_list.html'
    context_object_name = 'products'
    paginate_by = 20
    ordering = ['-created_at']

    def get_queryset(self):
        """QuerySetni filtratsiya"""
        queryset = super().get_queryset().select_related('category')
        queryset = queryset.filter(status='published')

        # Qidiruv
        query = self.request.GET.get('q')
        if query:
            queryset = queryset.filter(
                Q(name__icontains=query) |
                Q(description__icontains=query)
            )

        # Kategoriya bo'yicha filtr
        category_slug = self.kwargs.get('category_slug')
        if category_slug:
            category = get_object_or_404(Category, slug=category_slug)
            queryset = queryset.filter(category=category)

        return queryset

    def get_context_data(self, **kwargs):
        """Kontekst ma'lumotlarini qo'shish"""
        context = super().get_context_data(**kwargs)
        context['categories'] = Category.objects.all()
        context['query'] = self.request.GET.get('q')
        return context

class ProductDetailView(DetailView):
    """Mahsulot detallari (DetailView)"""
    model = Product
    template_name = 'shop/product_detail.html'
    context_object_name = 'product'
    slug_field = 'slug'
    slug_url_kwarg = 'slug'

    def get_queryset(self):
        """QuerySetni cheklash"""
        return super().get_queryset().filter(status='published')

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['related_products'] = Product.objects.filter(
            category=self.object.category,
            status='published'
        ).exclude(id=self.object.id)[:8]
        return context

class ProductCreateView(LoginRequiredMixin, CreateView):
    """Yangi mahsulot yaratish"""
    model = Product
    form_class = ProductForm
    template_name = 'shop/product_form.html'
    success_url = reverse_lazy('product_list')

    def form_valid(self, form):
        """Forma valid bo'lganda"""
        form.instance.created_by = self.request.user
        return super().form_valid(form)

class ProductUpdateView(LoginRequiredMixin, UserPassesTestMixin, UpdateView):
    """Mahsulotni tahrirlash"""
    model = Product
    form_class = ProductForm
    template_name = 'shop/product_form.html'
    slug_field = 'slug'
    slug_url_kwarg = 'slug'

    def test_func(self):
        """Foydalanuvchi ruxsatini tekshirish"""
        product = self.get_object()
        return self.request.user == product.created_by or self.request.user.is_staff

    def get_success_url(self):
        return reverse_lazy('product_detail', kwargs={'slug': self.object.slug})

class ProductDeleteView(LoginRequiredMixin, UserPassesTestMixin, DeleteView):
    """Mahsulotni o'chirish"""
    model = Product
    template_name = 'shop/product_confirm_delete.html'
    success_url = reverse_lazy('product_list')
    slug_field = 'slug'
    slug_url_kwarg = 'slug'

    def test_func(self):
        product = self.get_object()
        return self.request.user == product.created_by or self.request.user.is_staff
```

### View Decorators

```python
from django.views.decorators.cache import cache_page
from django.views.decorators.vary import vary_on_headers
from django.views.decorators.csrf import csrf_exempt, csrf_protect
from django.views.decorators.http import require_http_methods, require_POST, require_GET
from django.contrib.auth.decorators import permission_required

@cache_page(60 * 15)  # 15 daqiqa keshlash
@vary_on_headers('Cookie')
@require_GET
def cached_product_list(request):
    # ...
    pass

@require_POST
@csrf_protect
def process_order(request):
    # ...
    pass

@permission_required('shop.can_manage_products', raise_exception=True)
def admin_product_list(request):
    # ...
    pass
```

---

## 4. TEMPLATE LAYER

**Inglizcha:** The template layer provides a designer-friendly syntax for rendering information. Templates can inherit from each other, include other templates, and use filters and tags.

**O'zbekcha:** Shablon qatlami ma'lumotlarni ko'rsatish uchun dizaynerlar uchun qulay sintaksisni taqdim etadi. Shablonlar bir-biridan meros olishi, boshqa shablonlarni o'z ichiga olishi hamda filtr va teglardan foydalanishi mumkin.

### Template Dizayni

```html
<!-- base.html - Asosiy shablon -->
<!DOCTYPE html>
<html lang="uz">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{% block title %}Mening Do'konim{% endblock %}</title>
    {% load static %}
    <link rel="stylesheet" href="{% static 'css/style.css' %}" />
    {% block extra_css %}{% endblock %}
  </head>
  <body>
    <header>
      <nav>
        <div class="container">
          <a href="{% url 'home' %}">Bosh sahifa</a>
          <a href="{% url 'product_list' %}">Mahsulotlar</a>
          {% if user.is_authenticated %}
          <span>Salom, {{ user.username }}</span>
          <a href="{% url 'logout' %}">Chiqish</a>
          {% else %}
          <a href="{% url 'login' %}">Kirish</a>
          {% endif %}
        </div>
      </nav>
    </header>

    <main>
      <div class="container">
        {% block content %}
        <!-- Asosiy kontent -->
        {% endblock %}
      </div>
    </main>

    <footer>
      <div class="container">
        <p>&copy; 2026 Mening Do'konim</p>
      </div>
    </footer>

    <script src="{% static 'js/main.js' %}"></script>
    {% block extra_js %}{% endblock %}
  </body>
</html>
```

```html
<!-- product_list.html - Mahsulotlar ro'yxati -->
{% extends 'base.html' %} {% load static %} {% block title %}Mahsulotlar{%
endblock %} {% block content %}
<h1>Mahsulotlar</h1>

<!-- Qidiruv -->
<form method="get" action="{% url 'product_list' %}">
  <input
    type="text"
    name="q"
    value="{{ query|default:'' }}"
    placeholder="Qidirish..."
  />
  <button type="submit">Qidir</button>
</form>

<!-- Mahsulotlar grid -->
<div class="product-grid">
  {% for product in products %}
  <div class="product-card">
    {% if product.image %}
    <img src="{{ product.image.url }}" alt="{{ product.name }}" />
    {% else %}
    <div class="placeholder-image">Rasm yo'q</div>
    {% endif %}

    <h3>
      <a href="{% url 'product_detail' slug=product.slug %}">
        {{ product.name }}
      </a>
    </h3>
    <p class="price">${{ product.price|floatformat:2 }}</p>
    <p class="category">{{ product.category.name }}</p>

    {% if product.in_stock %}
    <span class="in-stock">✅ Sotuvda</span>
    {% else %}
    <span class="out-of-stock">❌ Sotuvda yo'q</span>
    {% endif %}
  </div>
  {% empty %}
  <p>Hozircha mahsulotlar mavjud emas.</p>
  {% endfor %}
</div>

<!-- Paginatsiya -->
{% if is_paginated %}
<div class="pagination">
  <span class="step-links">
    {% if page_obj.has_previous %}
    <a href="?page=1">&laquo; birinchi</a>
    <a href="?page={{ page_obj.previous_page_number }}">oldingi</a>
    {% endif %}

    <span class="current">
      Sahifa {{ page_obj.number }} / {{ page_obj.paginator.num_pages }}
    </span>

    {% if page_obj.has_next %}
    <a href="?page={{ page_obj.next_page_number }}">keyingi</a>
    <a href="?page={{ page_obj.paginator.num_pages }}">oxirgi &raquo;</a>
    {% endif %}
  </span>
</div>
{% endif %} {% endblock %}
```

### Custom Template Tags - Shaxsiy Teglar

```python
# templatetags/shop_tags.py
from django import template
from django.db.models import Count
from ..models import Category

register = template.Library()

@register.simple_tag
def get_categories():
    """Barcha kategoriyalarni olish"""
    return Category.objects.filter(products__status='published').distinct()

@register.simple_tag(takes_context=True)
def get_user_cart_count(context):
    """Foydalanuvchi savatidagi mahsulotlar soni"""
    user = context['request'].user
    if user.is_authenticated:
        return user.cart_items.count()
    return 0

@register.filter(name='currency')
def currency_format(value, symbol='$'):
    """Valyuta formatlash"""
    return f'{symbol}{value:,.2f}'

@register.filter(name='truncate_chars')
def truncate_chars(value, max_length=100):
    """Matnni belgilar soni bo'yicha qisqartirish"""
    if len(value) <= max_length:
        return value
    return value[:max_length] + '...'

@register.inclusion_tag('shop/tags/featured_products.html')
def featured_products(limit=5):
    """Featured mahsulotlarni ko'rsatish"""
    products = Product.objects.filter(
        is_featured=True,
        status='published'
    )[:limit]
    return {'products': products}
```

```html
<!-- Templates'da ishlatish -->
{% load shop_tags %}

<div class="sidebar">
  <h3>Kategoriyalar</h3>
  <ul>
    {% get_categories as categories %} {% for category in categories %}
    <li>
      <a href="{% url 'category_detail' slug=category.slug %}">
        {{ category.name }}
      </a>
    </li>
    {% endfor %}
  </ul>

  <h3>Mahsulot narxi: {{ product.price|currency:'UZS' }}</h3>
  <p>{{ product.description|truncate_chars:50 }}</p>

  <h3>Featured mahsulotlar</h3>
  {% featured_products limit=3 %}
</div>
```

### Template Inheritance - Meros

```html
<!-- base.html - asosiy shablon -->
{% block content %}{% endblock %}

<!-- child.html - bola shablon -->
{% extends 'base.html' %} {% block content %}...{% endblock %}
```

### Built-in Tags va Filters

| Tag/Filter         | Tavsif                    | Misol                                          |
| ------------------ | ------------------------- | ---------------------------------------------- | --- |
| `{% if %}`         | Shartli ko'rsatish        | `{% if user.is_authenticated %}`               |
| `{% for %}`        | Loop                      | `{% for product in products %}`                |
| `{% extends %}`    | Meros                     | `{% extends 'base.html' %}`                    |
| `{% include %}`    | Boshqa shablonni qo'shish | `{% include 'footer.html' %}`                  |
| `{% url %}`        | URL yaratish              | `{% url 'product_detail' slug=product.slug %}` |
| `{% load %}`       | Teglar yuklash            | `{% load static %}`                            |
| `{% csrf_token %}` | CSRF token                | Formalar uchun                                 |
| `{{ value          | default:"yo'q" }}`        | Default qiymat                                 | —   |
| `{{ value          | length }}`                | Uzunlik                                        | —   |
| `{{ value          | date:"Y-m-d" }}`          | Sana formatlash                                | —   |
| `{{ value          | upper }}`                 | Katta harflar                                  | —   |
| `{{ value          | lower }}`                 | Kichik harflar                                 | —   |
| `{{ value          | slugify }}`               | Slug yaratish                                  | —   |
| `{{ value          | linebreaksbr }}`          | Qator tanaffuslar                              | —   |

---

## 5. FORMS

**Inglizcha:** Django forms provide a way to handle HTML forms, perform validation, and manage data. They can be generated from models or defined manually.

**O'zbekcha:** Django formalari HTML formalarni boshqarish, validatsiya qilish va ma'lumotlarni boshqarish usulini taqdim etadi. Ular modellardan yaratilishi yoki qo'lda aniqlanishi mumkin.

### ModelForm

```python
# forms.py
from django import forms
from django.forms import inlineformset_factory
from .models import Product, ProductImage, Review

class ProductForm(forms.ModelForm):
    """Mahsulot formasi"""

    class Meta:
        model = Product
        fields = [
            'name', 'slug', 'category', 'price', 'stock',
            'description', 'image', 'status', 'is_featured', 'tags'
        ]
        widgets = {
            'description': forms.Textarea(attrs={
                'rows': 5,
                'placeholder': 'Mahsulot tavsifi...'
            }),
            'price': forms.NumberInput(attrs={'step': '0.01'}),
            'name': forms.TextInput(attrs={'class': 'form-control'}),
        }
        labels = {
            'name': 'Mahsulot nomi',
            'price': 'Narxi (USD)',
        }
        help_texts = {
            'slug': 'URL uchun noyob identifikator',
            'stock': 'Mavjud miqdori',
        }

    def clean_price(self):
        """Narx validatsiyasi"""
        price = self.cleaned_data.get('price')
        if price and price < 0:
            raise forms.ValidationError('Narx manfiy bo\'lishi mumkin emas')
        if price and price > 1000000:
            raise forms.ValidationError('Narx juda katta')
        return price

    def clean(self):
        """Umumiy validatsiya"""
        cleaned_data = super().clean()
        name = cleaned_data.get('name')
        slug = cleaned_data.get('slug')
        if name and slug:
            # Slug nomdan kelib chiqishi kerak
            if slugify(name) != slug:
                self.add_error('slug', 'Slug mahsulot nomiga mos kelishi kerak')
        return cleaned_data

# Inline Formset - bir nechta rasm uchun
ProductImageFormSet = inlineformset_factory(
    Product,
    ProductImage,
    fields=('image', 'caption', 'is_primary'),
    extra=3,
    max_num=5,
    can_delete=True
)
```

### Custom Form - Qo'lda Forma

```python
from django import forms
from django.contrib.auth.models import User
from django.core.validators import MinLengthValidator, EmailValidator

class ContactForm(forms.Form):
    """Bog'lanish formasi"""

    name = forms.CharField(
        max_length=100,
        label='Ismingiz',
        widget=forms.TextInput(attrs={'class': 'form-control'})
    )

    email = forms.EmailField(
        label='Email manzilingiz',
        validators=[EmailValidator()],
        widget=forms.EmailInput(attrs={'class': 'form-control'})
    )

    subject = forms.CharField(
        max_length=200,
        label='Mavzu',
        widget=forms.TextInput(attrs={'class': 'form-control'})
    )

    message = forms.CharField(
        label='Xabar',
        widget=forms.Textarea(attrs={'rows': 5, 'class': 'form-control'}),
        validators=[MinLengthValidator(10)]
    )

    priority = forms.ChoiceField(
        choices=[
            ('low', 'Past'),
            ('medium', 'O\'rta'),
            ('high', 'Yuqori'),
        ],
        widget=forms.RadioSelect,
        initial='medium'
    )

    agree_terms = forms.BooleanField(
        label='Shartlarga roziman',
        required=True,
        error_messages={'required': 'Shartlarni qabul qilishingiz kerak'}
    )

    def clean_message(self):
        """Xabar validatsiyasi"""
        message = self.cleaned_data.get('message')
        if 'spam' in message.lower():
            raise forms.ValidationError('Xabar spam so\'zlarini o\'z ichiga oladi')
        return message
```

### Formani View'da ishlatish

```python
from django.views.generic import CreateView, UpdateView
from django.contrib import messages
from django.shortcuts import render, redirect
from .forms import ProductForm, ProductImageFormSet, ContactForm

# ModelForm bilan
class ProductCreateView(LoginRequiredMixin, CreateView):
    model = Product
    form_class = ProductForm
    template_name = 'shop/product_form.html'
    success_url = reverse_lazy('product_list')

    def form_valid(self, form):
        """Formani saqlash"""
        form.instance.created_by = self.request.user
        response = super().form_valid(form)
        messages.success(self.request, 'Mahsulot yaratildi!')
        return response

# FormSet bilan
def product_create_with_images(request):
    if request.method == 'POST':
        product_form = ProductForm(request.POST, request.FILES)
        formset = ProductImageFormSet(request.POST, request.FILES)
        if product_form.is_valid() and formset.is_valid():
            product = product_form.save(commit=False)
            product.created_by = request.user
            product.save()
            formset.instance = product
            formset.save()
            return redirect('product_detail', slug=product.slug)
    else:
        product_form = ProductForm()
        formset = ProductImageFormSet()

    return render(request, 'shop/product_form_with_images.html', {
        'product_form': product_form,
        'formset': formset,
    })

# Custom Form
def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # Email jo'natish yoki ma'lumotlarni saqlash
            return redirect('contact_success')
    else:
        form = ContactForm()

    return render(request, 'contact.html', {'form': form})
```

### Forma Renderlash

```html
<!-- Template'da forma renderlash -->
<form method="post" enctype="multipart/form-data">
  {% csrf_token %} {{ form.non_field_errors }} {% for field in form %}
  <div class="form-group">
    {{ field.label_tag }} {{ field }} {% if field.help_text %}
    <small class="help-text">{{ field.help_text }}</small>
    {% endif %} {% if field.errors %}
    <div class="errors">{{ field.errors }}</div>
    {% endif %}
  </div>
  {% endfor %}

  <button type="submit" class="btn btn-primary">Saqlash</button>
</form>
```

### Form Widgets

| Widget               | Tavsif                                       |
| -------------------- | -------------------------------------------- |
| `TextInput`          | Matn kiritish maydoni                        |
| `Textarea`           | Ko'p qatorli matn maydoni                    |
| `EmailInput`         | Email kiritish maydoni                       |
| `URLInput`           | URL kiritish maydoni                         |
| `NumberInput`        | Raqam kiritish maydoni                       |
| `PasswordInput`      | Parol kiritish maydoni                       |
| `DateInput`          | Sana kiritish maydoni                        |
| `DateTimeInput`      | Sana va vaqt kiritish maydoni                |
| `CheckboxInput`      | Belgilash katakchasi                         |
| `Select`             | Tanlash menyusi                              |
| `RadioSelect`        | Radio tugmalar                               |
| `FileInput`          | Fayl yuklash                                 |
| `ClearableFileInput` | Faylni tozalash imkoniyati                   |
| `ColorInput`         | Rang tanlash (Django 5.2 yangiligi)          |
| `SearchInput`        | Qidiruv maydoni (Django 5.2 yangiligi)       |
| `TelInput`           | Telefon raqam maydoni (Django 5.2 yangiligi) |

### BoundField - Forma Maydonlarini Moslashtirish (Django 5.2)

```python
# Django 5.2 da BoundField ni moslashtirish
from django import forms

class CustomBoundField(forms.BoundField):
    custom_class = "custom"

    def css_classes(self, extra_classes=None):
        result = super().css_classes(extra_classes)
        if self.custom_class not in result:
            result += f" {self.custom_class}"
        return result.strip()

class CustomForm(forms.Form):
    bound_field_class = CustomBoundField

    name = forms.CharField(
        label="Ismingiz",
        max_length=100,
        widget=forms.TextInput(attrs={"class": "name-input"})
    )
    email = forms.EmailField(label="Email manzili")
```

---

## 6. ADMIN INTERFEYSI

**Inglizcha:** Django's admin interface is an automatically generated, customizable interface for managing your application's data. It's one of Django's most popular features.

**O'zbekcha:** Django admin interfeysi - bu ilovangiz ma'lumotlarini boshqarish uchun avtomatik yaratilgan, moslashtiriladigan interfeys. Bu Django'ning eng mashhur xususiyatlaridan biridir.

### Asosiy Admin Sozlamalari

```python
# admin.py
from django.contrib import admin
from django.utils.html import format_html
from django.db.models import Count
from .models import Category, Product, ProductImage, Order, OrderItem

class ProductImageInline(admin.TabularInline):
    """Mahsulot rasmlari uchun inline"""
    model = ProductImage
    extra = 1
    fields = ('image', 'caption', 'is_primary')
    max_num = 5

class CategoryAdmin(admin.ModelAdmin):
    list_display = ('name', 'slug', 'product_count', 'created_at')
    list_display_links = ('name',)
    prepopulated_fields = {'slug': ('name',)}
    search_fields = ('name', 'description')
    ordering = ('name',)

    def product_count(self, obj):
        """Mahsulotlar soni"""
        return obj.products.count()
    product_count.short_description = 'Mahsulotlar soni'
    product_count.admin_order_field = 'product_count'

@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    """Mahsulot admin interfeysi"""

    # Ko'rsatiladigan ustunlar
    list_display = (
        'id', 'name', 'category', 'price', 'stock',
        'status', 'is_featured', 'created_at', 'image_preview'
    )
    list_display_links = ('id', 'name')
    list_filter = ('status', 'is_featured', 'category', 'created_at')
    search_fields = ('name', 'slug', 'description')
    prepopulated_fields = {'slug': ('name',)}
    readonly_fields = ('created_at', 'updated_at')
    date_hierarchy = 'created_at'
    ordering = ('-created_at',)
    list_per_page = 25

    # Inline
    inlines = [ProductImageInline]

    # Filter
    list_select_related = ('category',)

    # Actionlar
    actions = ['make_published', 'make_draft', 'make_featured']

    # Fieldlar guruhi
    fieldsets = (
        ('Asosiy ma\'lumotlar', {
            'fields': ('name', 'slug', 'category', 'price', 'stock')
        }),
        ('Tavsif', {
            'fields': ('description', 'image'),
            'classes': ('wide',)
        }),
        ('Holat', {
            'fields': ('status', 'is_featured', 'tags'),
            'classes': ('collapse',)
        }),
        ('Vaqt', {
            'fields': ('created_at', 'updated_at'),
            'classes': ('collapse',)
        }),
    )

    def image_preview(self, obj):
        """Rasm oldindan ko'rish"""
        if obj.image:
            return format_html(
                '<img src="{}" width="50" height="50" style="object-fit:cover;" />',
                obj.image.url
            )
        return 'Rasm yo\'q'
    image_preview.short_description = 'Rasm'

    def get_queryset(self, request):
        """QuerySetni optimallashtirish"""
        return super().get_queryset(request).select_related('category')

    @admin.action(description="Tanlangan mahsulotlarni e'lon qilish")
    def make_published(self, request, queryset):
        """Action: e'lon qilish"""
        queryset.update(status='published')
        self.message_user(request, "Mahsulotlar e'lon qilindi")

    @admin.action(description="Tanlangan mahsulotlarni qoralama qilish")
    def make_draft(self, request, queryset):
        queryset.update(status='draft')
        self.message_user(request, "Mahsulotlar qoralama qilindi")

    @admin.action(description="Tanlangan mahsulotlarni featured qilish")
    def make_featured(self, request, queryset):
        queryset.update(is_featured=True)
        self.message_user(request, "Mahsulotlar featured qilindi")

    def save_model(self, request, obj, form, change):
        """Modelni saqlashdan oldin"""
        if not change:
            obj.created_by = request.user
        super().save_model(request, obj, form, change)

# Admin registratsiyasi
admin.site.register(Category, CategoryAdmin)
admin.site.register(Order)
admin.site.register(OrderItem)
```

### Admin Header va Site Title

```python
# admin.py yoki urls.py da
from django.contrib.admin import AdminSite

class CustomAdminSite(AdminSite):
    site_header = "Mening Do'konim Admin"
    site_title = "Mening Do'konim"
    index_title = "Dashboard"

admin_site = CustomAdminSite(name='myadmin')

# yoki
admin.site.site_header = "Mening Do'konim Admin"
admin.site.site_title = "Mening Do'konim"
admin.site.index_title = "Dashboard"
```

### Admin Template Override

```html
<!-- templates/admin/index.html - Admin dashboard -->
{% extends "admin/index.html" %} {% block content %} {{ block.super }}
<div class="admin-custom-widget">
  <h2>Qo'shimcha ma'lumotlar</h2>
  <p>Bugungi buyurtmalar soni: {{ orders_today }}</p>
</div>
{% endblock %}
```

---

## 7. AUTENTIFIKATSIYA VA RUXSATLAR

**Inglizcha:** Django provides a robust authentication system that handles user accounts, groups, permissions, and session management.

**O'zbekcha:** Django foydalanuvchi hisoblari, guruhlar, ruxsatlar va seanslarni boshqaradigan kuchli autentifikatsiya tizimini taqdim etadi.

### Custom User Model

```python
# models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    """Maxsus foydalanuvchi modeli"""

    # Qo'shimcha fieldlar
    phone_number = models.CharField(max_length=15, blank=True)
    date_of_birth = models.DateField(null=True, blank=True)
    address = models.TextField(blank=True)
    profile_image = models.ImageField(
        upload_to='profiles/%Y/%m/',
        blank=True,
        null=True
    )
    email_verified = models.BooleanField(default=False)
    last_activity = models.DateTimeField(null=True, blank=True)

    class Meta:
        db_table = 'users'
        verbose_name = 'Foydalanuvchi'
        verbose_name_plural = 'Foydalanuvchilar'

    def __str__(self):
        return self.get_full_name() or self.username

    @property
    def is_active_user(self):
        """Foydalanuvchi faolligi"""
        return self.is_active and self.email_verified
```

```python
# settings.py
AUTH_USER_MODEL = 'shop.User'
```

### Authentication Views

```python
# urls.py
from django.urls import path
from django.contrib.auth import views as auth_views
from .views import (
    LoginView, LogoutView, RegisterView,
    ProfileView, ProfileUpdateView, PasswordChangeView
)

urlpatterns = [
    # Login/Logout
    path('login/', LoginView.as_view(), name='login'),
    path('logout/', LogoutView.as_view(), name='logout'),
    path('register/', RegisterView.as_view(), name='register'),

    # Profile
    path('profile/', ProfileView.as_view(), name='profile'),
    path('profile/edit/', ProfileUpdateView.as_view(), name='profile_edit'),

    # Parol
    path('password-change/', PasswordChangeView.as_view(), name='password_change'),
    path('password-reset/', auth_views.PasswordResetView.as_view(), name='password_reset'),
    path('password-reset/done/', auth_views.PasswordResetDoneView.as_view(), name='password_reset_done'),
    path('reset/<uidb64>/<token>/', auth_views.PasswordResetConfirmView.as_view(), name='password_reset_confirm'),
    path('reset/done/', auth_views.PasswordResetCompleteView.as_view(), name='password_reset_complete'),
]
```

```python
# views.py
from django.contrib.auth import login, logout, authenticate, update_session_auth_hash
from django.contrib.auth.mixins import LoginRequiredMixin
from django.views.generic import CreateView, UpdateView, DetailView
from django.urls import reverse_lazy
from django.contrib import messages
from .forms import UserRegistrationForm, UserProfileForm
from .models import User

class RegisterView(CreateView):
    """Foydalanuvchi ro'yxatdan o'tish"""
    model = User
    form_class = UserRegistrationForm
    template_name = 'registration/register.html'
    success_url = reverse_lazy('login')

    def form_valid(self, form):
        """Ro'yxatdan o'tishdan keyin avtomatik login"""
        response = super().form_valid(form)
        user = form.save()
        login(self.request, user)
        messages.success(self.request, "Ro'yxatdan o'tdingiz!")
        return response

class ProfileView(LoginRequiredMixin, DetailView):
    """Foydalanuvchi profili"""
    model = User
    template_name = 'profile.html'
    context_object_name = 'user'

    def get_object(self):
        return self.request.user

class ProfileUpdateView(LoginRequiredMixin, UpdateView):
    """Profilni tahrirlash"""
    model = User
    form_class = UserProfileForm
    template_name = 'profile_edit.html'
    success_url = reverse_lazy('profile')

    def get_object(self):
        return self.request.user
```

### Permission - Ruxsatlar

```python
# models.py - Custom permission
class Product(models.Model):
    # ...

    class Meta:
        permissions = [
            ("can_publish_product", "Mahsulotni e'lon qilish huquqi"),
            ("can_archive_product", "Mahsulotni arxivlash huquqi"),
            ("can_manage_inventory", "Inventarizatsiyani boshqarish huquqi"),
        ]
```

```python
# views.py - Permission tekshirish
from django.contrib.auth.decorators import permission_required
from django.contrib.auth.mixins import PermissionRequiredMixin

@permission_required('shop.can_publish_product', raise_exception=True)
def publish_product(request, product_id):
    # ...
    pass

class ProductPublishView(PermissionRequiredMixin, UpdateView):
    permission_required = 'shop.can_publish_product'
    # ...
```

```python
# Templateda permission tekshirish
{% if perms.shop.can_publish_product %}
    <a href="{% url 'publish_product' product.id %}">E'lon qilish</a>
{% endif %}
```

### Groups - Guruhlar

```python
# admin.py - Guruhlar va ruxsatlar
from django.contrib.auth.models import Group, Permission

class GroupAdmin(admin.ModelAdmin):
    list_display = ('name', 'permission_count')
    filter_horizontal = ('permissions',)

    def permission_count(self, obj):
        return obj.permissions.count()
    permission_count.short_description = 'Ruxsatlar soni'

admin.site.unregister(Group)
admin.site.register(Group, GroupAdmin)

# Guruh yaratish
def create_groups():
    editor_group, created = Group.objects.get_or_create(name='Editor')
    editor_group.permissions.add(
        Permission.objects.get(codename='add_product'),
        Permission.objects.get(codename='change_product'),
        Permission.objects.get(codename='delete_product'),
        Permission.objects.get(codename='can_publish_product'),
    )

    viewer_group, created = Group.objects.get_or_create(name='Viewer')
    viewer_group.permissions.add(
        Permission.objects.get(codename='view_product'),
    )
```

### Custom Authentication Backend

```python
# auth_backends.py
from django.contrib.auth.backends import ModelBackend
from django.contrib.auth import get_user_model
from django.db.models import Q

User = get_user_model()

class EmailOrUsernameBackend(ModelBackend):
    """Email yoki username orqali autentifikatsiya"""

    def authenticate(self, request, username=None, password=None, **kwargs):
        if username is None:
            username = kwargs.get('email')

        try:
            user = User.objects.get(
                Q(username__iexact=username) |
                Q(email__iexact=username)
            )
        except User.DoesNotExist:
            return None

        if user.check_password(password) and self.user_can_authenticate(user):
            return user
        return None
```

```python
# settings.py
AUTHENTICATION_BACKENDS = [
    'shop.auth_backends.EmailOrUsernameBackend',
    'django.contrib.auth.backends.ModelBackend',
]
```

---

## 8. MIGRATIONS

**Inglizcha:** Migrations are Django's way of propagating changes you make to your models into your database schema.

**O'zbekcha:** Migratsiyalar - bu Django'da modellarga kiritilgan o'zgarishlarni ma'lumotlar bazasi sxemasiga ko'chirish usuli.

### Asosiy Migratsiya Buyruqlari

```bash
# Migratsiya yaratish
python manage.py makemigrations
python manage.py makemigrations shop  # Faqat shop ilovasi uchun
python manage.py makemigrations --name add_status_field  # Nom berish

# Migratsiyani qo'llash
python manage.py migrate
python manage.py migrate shop  # Faqat shop ilovasi uchun
python manage.py migrate shop 0002  # Aniq migratsiyagacha

# Migratsiya holatini ko'rish
python manage.py showmigrations
python manage.py showmigrations shop

# Migratsiyani qaytarish
python manage.py migrate shop 0001  # Oldingi holatga qaytish
python manage.py migrate shop zero  # Boshlang'ich holatga qaytish

# SQL ni ko'rish
python manage.py sqlmigrate shop 0002
```

### Custom Migratsiya Yaratish

```python
# migrations/0003_add_data_migration.py
from django.db import migrations

def add_initial_categories(apps, schema_editor):
    """Dastlabki kategoriyalarni qo'shish"""
    Category = apps.get_model('shop', 'Category')
    categories = [
        'Elektronika', 'Kiyim', 'Kitoblar', 'O'yinchoqlar', 'Uy jihozlari'
    ]
    for name in categories:
        Category.objects.create(name=name, slug=slugify(name))

def remove_categories(apps, schema_editor):
    """Kategoriyalarni o'chirish"""
    Category = apps.get_model('shop', 'Category')
    Category.objects.all().delete()

class Migration(migrations.Migration):
    dependencies = [
        ('shop', '0002_auto_20260101_1200'),
    ]

    operations = [
        migrations.RunPython(add_initial_categories, remove_categories),

        # Raw SQL
        migrations.RunSQL(
            sql="ALTER TABLE shop_product ADD COLUMN new_field INTEGER DEFAULT 0;",
            reverse_sql="ALTER TABLE shop_product DROP COLUMN new_field;"
        ),
    ]
```

### Migratsiya Fayl Tuzilishi

```python
# migration fayl misoli
from django.db import migrations, models

class Migration(migrations.Migration):
    initial = True  # Birinchi migratsiya

    dependencies = [
        ('shop', '0001_initial'),
    ]

    operations = [
        migrations.CreateModel(
            name='Product',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('name', models.CharField(db_index=True, max_length=200)),
                ('price', models.DecimalField(decimal_places=2, max_digits=10)),
                ('status', models.CharField(choices=[('draft', 'Qoralama'), ('published', 'E\'lon qilingan')], default='draft', max_length=20)),
            ],
        ),
        migrations.AddField(
            model_name='product',
            name='slug',
            field=models.SlugField(blank=True, max_length=200, unique=True),
        ),
        migrations.AlterField(
            model_name='product',
            name='price',
            field=models.DecimalField(decimal_places=2, help_text='USD da narx', max_digits=12),
        ),
        migrations.RenameField(
            model_name='product',
            old_name='name',
            new_name='title',
        ),
        migrations.RemoveField(
            model_name='product',
            name='old_field',
        ),
        migrations.AlterModelOptions(
            name='product',
            options={'ordering': ['-created_at'], 'verbose_name': 'Mahsulot'},
        ),
    ]
```

### Migratsiya Xatoliklarni Tuzatish

```bash
# Migratsiya xatosi bo'lganda
python manage.py makemigrations --merge  # Ikki migratsiyani birlashtirish

# Fakemigrate (migratsiyani qo'llamay, belgilash)
python manage.py migrate --fake shop 0002

# Migratsiyani yangilash
python manage.py makemigrations --name update_fields --empty shop
```

---

## 9. ORM - QUERYSET API

**Inglizcha:** The QuerySet API is Django's powerful Object-Relational Mapper that allows you to interact with your database using Python.

**O'zbekcha:** QuerySet API - bu Django'ning kuchli ORM (Object-Relational Mapper) tizimi bo'lib, ma'lumotlar bazasi bilan Python orqali ishlash imkonini beradi.

### Asosiy QuerySet Metodlari

```python
from django.db.models import Q, F, Count, Sum, Avg, Max, Min
from .models import Product, Category, Order

# ---------- FILTRATION ----------
# Filter
products = Product.objects.filter(status='published', price__gte=10)
products = Product.objects.exclude(stock=0)

# Complex filters with Q
products = Product.objects.filter(
    Q(price__lte=50) | Q(category__name='Elektronika'),
    status='published'
)

# Lookups
products = Product.objects.filter(
    name__icontains='laptop',  # case-insensitive contains
    created_at__year=2026,
    price__range=(100, 500),
    category__in=[1, 2, 3],
    stock__gt=0,
    status__isnull=False,
)

# ---------- RETRIEVAL ----------
# Get single object
product = Product.objects.get(id=1)
product = Product.objects.get(slug='my-product-slug')

# First/Last
first_product = Product.objects.first()
last_product = Product.objects.last()
earliest_product = Product.objects.earliest('created_at')
latest_product = Product.objects.latest('created_at')

# Exists
exists = Product.objects.filter(status='published').exists()

# Count
count = Product.objects.filter(status='published').count()

# ---------- ORDERING ----------
products = Product.objects.order_by('name')  # Ascending
products = Product.objects.order_by('-price', 'name')  # Desc then Asc
products = Product.objects.order_by('?')  # Random

# ---------- SLICING ----------
products = Product.objects.all()[10:20]  # Pagination
first_five = Product.objects.all()[:5]
last_five = Product.objects.all().order_by('-id')[:5]

# ---------- CREATION ----------
# Create
product = Product.objects.create(
    name='Yangi Mahsulot',
    price=99.99,
    status='published'
)

# Get or create
product, created = Product.objects.get_or_create(
    slug='my-product',
    defaults={'name': 'My Product', 'price': 99.99}
)

# Update or create
product, created = Product.objects.update_or_create(
    slug='my-product',
    defaults={'price': 150.00}
)

# Bulk create
products = [
    Product(name=f'Product {i}', price=10.00)
    for i in range(100)
]
Product.objects.bulk_create(products, batch_size=50)

# ---------- UPDATE ----------
# Update single
product = Product.objects.get(id=1)
product.price = 200.00
product.save()

# Update many
Product.objects.filter(category_id=1).update(price=F('price') * 1.10)

# Bulk update
products = Product.objects.filter(stock__lt=10)[:50]
for product in products:
    product.is_featured = True
Product.objects.bulk_update(products, ['is_featured'])

# ---------- DELETE ----------
product = Product.objects.get(id=1)
product.delete()

Product.objects.filter(stock=0).delete()

# ---------- AGGREGATION ----------
stats = Product.objects.aggregate(
    total_products=Count('id'),
    avg_price=Avg('price'),
    max_price=Max('price'),
    min_price=Min('price'),
    total_stock=Sum('stock')
)

# Group by
category_stats = Product.objects.values('category__name').annotate(
    product_count=Count('id'),
    avg_price=Avg('price')
)

# ---------- ANNOTATION ----------
from django.db.models import F, ExpressionWrapper, DecimalField

products = Product.objects.annotate(
    discounted_price=ExpressionWrapper(
        F('price') * 0.9,
        output_field=DecimalField(max_digits=10, decimal_places=2)
    ),
    total_reviews=Count('reviews'),
    average_rating=Avg('reviews__rating')
).filter(discounted_price__lte=100)

# ---------- RELATED OBJECTS ----------
# Select related (JOIN)
products = Product.objects.select_related('category').all()
for product in products:
    print(product.category.name)  # No extra query

# Prefetch related
products = Product.objects.prefetch_related('tags', 'images').all()
for product in products:
    for tag in product.tags.all():  # No extra query
        print(tag.name)

# ---------- VALUES ----------
product_data = Product.objects.filter(status='published').values(
    'id', 'name', 'price', 'category__name'
)

product_list = Product.objects.values_list(
    'name', 'price', 'slug'
)

names_only = Product.objects.values_list('name', flat=True)  # ['Product1', 'Product2']

# ---------- SET OPERATIONS ----------
published = Product.objects.filter(status='published')
featured = Product.objects.filter(is_featured=True)

# Union
union_qs = published.union(featured)

# Intersection
intersection_qs = published.intersection(featured)

# Difference
diff_qs = published.difference(featured)

# ---------- DISTINCT ----------
unique_categories = Product.objects.values('category').distinct()
unique_names = Product.objects.values_list('name', flat=True).distinct()

# ---------- RAW SQL ----------
products = Product.objects.raw('SELECT * FROM shop_product WHERE price > %s', [100])

# ---------- EXPLAIN ----------
explain = Product.objects.filter(price__gt=100).explain(verbose=True, analyze=True)
```

### Advanced ORM

```python
from django.db.models import F, Value, Case, When, Q, Subquery, OuterRef, Exists
from django.db.models.functions import Concat, Lower, Length, Now

# ---------- F() EXPRESSIONS ----------
Product.objects.update(price=F('price') * 1.10)  # 10% increase
Product.objects.filter(stock__gte=F('price') / 100)

# ---------- CASE / WHEN ----------
products = Product.objects.annotate(
    price_category=Case(
        When(price__lt=50, then=Value('Arzon')),
        When(price__lt=200, then=Value('O\'rta')),
        default=Value('Qimmat'),
        output_field=models.CharField()
    )
)

# ---------- SUBQUERIES ----------
# Get categories with at least one product
categories = Category.objects.annotate(
    product_count=Count('products')
).filter(product_count__gt=0)

# Subquery
subquery = Product.objects.filter(
    category=OuterRef('id')
).values('category').annotate(
    count=Count('id')
).values('count')
categories = Category.objects.annotate(
    product_count=Subquery(subquery)
)

# Exists
has_products = Category.objects.filter(
    Exists(Product.objects.filter(category=OuterRef('id')))
)

# ---------- WINDOW FUNCTIONS ----------
from django.db.models import Window
from django.db.models.window import RowNumber

products = Product.objects.annotate(
    row_number=Window(
        expression=RowNumber(),
        partition_by=[F('category')],
        order_by=F('price').desc()
    )
).filter(row_number__lte=3)  # Top 3 per category

# ---------- DEFER / ONLY ----------
# Load only specific fields
products = Product.objects.only('name', 'price')
products = Product.objects.defer('description', 'image')  # Skip large fields

# ---------- ITERATOR ----------
for product in Product.objects.iterator(chunk_size=1000):
    process_product(product)
```

---

## 10. MIDDLEWARE

**Inglizcha:** Middleware is a framework of hooks into Django's request/response processing. It's a way to globally alter inputs or outputs.

**O'zbekcha:** Middleware - bu Django'ning so'rov/javob jarayoniga ulanishlar tizimi. Bu global darajada kirish yoki chiqishlarni o'zgartirish usuli.

### Custom Middleware

```python
# middleware.py
import time
import logging
from django.utils import timezone
from django.utils.deprecation import MiddlewareMixin

logger = logging.getLogger(__name__)

class RequestLoggingMiddleware(MiddlewareMixin):
    """So'rovlarni loglash middleware'i"""

    def process_request(self, request):
        """So'rov kelganda"""
        request.start_time = time.time()
        logger.info(f"Request: {request.method} {request.path}")

    def process_response(self, request, response):
        """Javob ketganda"""
        if hasattr(request, 'start_time'):
            duration = time.time() - request.start_time
            logger.info(
                f"Response: {request.method} {request.path} "
                f"- {response.status_code} - {duration:.3f}s"
            )
        return response

    def process_exception(self, request, exception):
        """Xatolik yuz berganda"""
        logger.error(
            f"Exception: {request.method} {request.path} - {str(exception)}"
        )
        # Xatolikni qayta ishlash yoki loglash
        return None

class ActiveUserMiddleware(MiddlewareMixin):
    """Faol foydalanuvchini kuzatish"""

    def process_request(self, request):
        if request.user.is_authenticated:
            User = get_user_model()
            User.objects.filter(id=request.user.id).update(
                last_activity=timezone.now()
            )

class MaintenanceMiddleware(MiddlewareMixin):
    """Saytni texnik ish vaqtida yopish"""

    def process_request(self, request):
        if request.path.startswith('/admin'):
            return  # Adminni yopmaslik

        if settings.MAINTENANCE_MODE:
            from django.http import HttpResponse
            return HttpResponse("Sayt texnik ish vaqtida", status=503)
        return None

class SecurityHeadersMiddleware(MiddlewareMixin):
    """Xavfsizlik headerlarini qo'shish"""

    def process_response(self, request, response):
        response['X-Content-Type-Options'] = 'nosniff'
        response['X-Frame-Options'] = 'DENY'
        response['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'
        response['Referrer-Policy'] = 'same-origin'
        response['Permissions-Policy'] = 'geolocation=(), microphone=(), camera=()'
        return response
```

### Middleware Sozlamalari

```python
# settings.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',

    # Custom middleware
    'shop.middleware.RequestLoggingMiddleware',
    'shop.middleware.ActiveUserMiddleware',
    'shop.middleware.SecurityHeadersMiddleware',
]

# Maintenance mode
MAINTENANCE_MODE = False  # True bo'lganda sayt yopiladi
```

### Django Built-in Middleware

| Middleware                 | Tavsif                                  |
| -------------------------- | --------------------------------------- |
| `SecurityMiddleware`       | Xavfsizlik headerlari (HSTS, XSS, CSRF) |
| `SessionMiddleware`        | Seans boshqaruvi                        |
| `CommonMiddleware`         | Slash qo'shish, etag, user_agent        |
| `CsrfViewMiddleware`       | CSRF himoyasi                           |
| `AuthenticationMiddleware` | Foydalanuvchi autentifikatsiyasi        |
| `MessageMiddleware`        | Xabarlar (messages)                     |
| `XFrameOptionsMiddleware`  | Clickjacking himoyasi                   |

---

## 11. SIGNALS

**Inglizcha:** Signals allow decoupled applications to get notified when certain actions occur elsewhere in the framework.

**O'zbekcha:** Signallar bir-biridan mustaqil ilovalarga framework'da boshqa joylarda sodir bo'ladigan harakatlar haqida xabar olish imkonini beradi.

### Signal Yaratish

```python
# signals.py
from django.db.models.signals import (
    pre_save, post_save, pre_delete, post_delete,
    m2m_changed, pre_migrate, post_migrate
)
from django.dispatch import receiver
from django.contrib.auth import get_user_model
from django.core.mail import send_mail
from django.template.loader import render_to_string
from .models import Product, Order, ProductImage

User = get_user_model()

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    """Foydalanuvchi yaratilganda profil yaratish"""
    if created:
        from .models import Profile
        Profile.objects.create(user=instance)

@receiver(post_save, sender=Product)
def product_saved_notification(sender, instance, created, **kwargs):
    """Mahsulot saqlanganda xabar yuborish"""
    if created:
        # Yangi mahsulot yaratilganda
        subject = f"Yangi mahsulot: {instance.name}"
        message = f"Yangi mahsulot qo'shildi: {instance.name}\nNarxi: {instance.price}$"
        admin_emails = User.objects.filter(is_staff=True).values_list('email', flat=True)
        send_mail(subject, message, 'admin@myshop.com', list(admin_emails))

@receiver(pre_save, sender=Product)
def product_pre_save(sender, instance, **kwargs):
    """Saqlashdan oldin slug yaratish"""
    if not instance.slug:
        from django.utils.text import slugify
        instance.slug = slugify(instance.name)

@receiver(pre_delete, sender=Product)
def product_pre_delete(sender, instance, **kwargs):
    """Mahsulot o'chirilganda rasmlarni o'chirish"""
    if instance.image:
        instance.image.delete(save=False)

@receiver(m2m_changed, sender=Product.tags.through)
def product_tags_changed(sender, instance, action, **kwargs):
    """Mahsulot teglari o'zgarganda"""
    if action == 'post_add':
        # Teg qo'shilganda
        pass
    elif action == 'post_remove':
        # Teg o'chirilganda
        pass

@receiver(post_save, sender=Order)
def order_saved(sender, instance, created, **kwargs):
    """Buyurtma saqlanganda email jo'natish"""
    if created:
        context = {'order': instance}
        html_message = render_to_string('emails/order_confirmation.html', context)
        send_mail(
            subject='Buyurtma tasdiqlandi',
            message='Buyurtmangiz qabul qilindi',
            from_email='admin@myshop.com',
            recipient_list=[instance.user.email],
            html_message=html_message
        )

@receiver(post_migrate)
def create_default_groups(sender, **kwargs):
    """Migratsiyadan keyin default guruhlar yaratish"""
    from django.contrib.auth.models import Group, Permission

    if sender.name == 'shop':  # Faqat shop ilovasi uchun
        group, created = Group.objects.get_or_create(name='Customer')
        if created:
            permissions = Permission.objects.filter(
                codename__in=['view_product', 'view_category']
            )
            group.permissions.set(permissions)
```

### Signal Ulanishi

```python
# apps.py - Ilova tayyor bo'lganda signallarni ulash
from django.apps import AppConfig

class ShopConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'shop'
    verbose_name = 'Do\'kon'

    def ready(self):
        """Ilova tayyor bo'lganda signallarni import qilish"""
        import shop.signals
```

### Signal Qo'llash Misollari

```python
# Signallarni manfiy tomonlari:
# 1. Debug qilish qiyin
# 2. Transaksiya xavfi
# 3. Performancega ta'sir qiladi

# Yaxshi signal ishlatish usuli:
@receiver(post_save, sender=Order)
def order_confirmation(sender, instance, **kwargs):
    # Celery bilan asinxron ishlatish
    from .tasks import send_order_confirmation
    send_order_confirmation.delay(instance.id)  # Asinxron email

# Signal yaratish (custom signal)
from django.dispatch import Signal

product_viewed = Signal()  # Mahsulot ko'rilganda
order_completed = Signal()  # Buyurtma tugaganda

# Signalni ishga tushirish
def product_detail(request, slug):
    product = get_object_or_404(Product, slug=slug)
    product_viewed.send(sender=Product, product=product, user=request.user)
    # ...

# Signalni qabul qilish
@receiver(product_viewed)
def log_product_view(sender, product, user, **kwargs):
    from .models import ProductView
    ProductView.objects.create(product=product, user=user)
```

---

## 12. CACHING

**Inglizcha:** Caching is the process of storing copies of files in a cache, or temporary storage location, so that they can be accessed more quickly.

**O'zbekcha:** Keshlash - bu fayllarning nusxalarini kesh yoki vaqtinchalik saqlash joyida saqlash jarayoni bo'lib, ularga tezroq kirish imkonini beradi.

### Kesh Sozlamalari

```python
# settings.py
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379/1',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
            'PASSWORD': 'my_secret_password',
            'SOCKET_TIMEOUT': 5,
            'RETRY_ON_TIMEOUT': True,
        },
        'KEY_PREFIX': 'myshop',
        'TIMEOUT': 60 * 15,  # 15 daqiqa
    }
}

# Yoki memory cache
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.locmem.LocMemCache',
        'LOCATION': 'unique-snowflake',
    }
}

# Session kesh
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
SESSION_CACHE_ALIAS = 'default'
```

### View Caching

```python
from django.views.decorators.cache import cache_page
from django.views.decorators.vary import vary_on_headers, vary_on_cookie

@cache_page(60 * 15)  # 15 daqiqa
def product_list(request):
    # ...
    pass

@cache_page(60 * 60 * 24)  # 1 kun
@vary_on_headers('User-Agent')  # User-agent bo'yicha turli kesh
def product_detail(request, slug):
    # ...
    pass

@cache_page(60 * 5)
@vary_on_cookie  # Cookie bo'yicha turli kesh
def user_dashboard(request):
    # ...
    pass
```

### Template Fragment Caching

```html
{% load cache %}

<!-- Kesh bloki -->
{% cache 500 sidebar request.user.id %}
<div class="sidebar">
  <h3>Foydalanuvchi ma'lumotlari</h3>
  <p>Ism: {{ user.username }}</p>
  <p>Email: {{ user.email }}</p>
</div>
{% endcache %}

<!-- Bir nechta o'zgaruvchi -->
{% cache 300 product_card product.id category.id %}
<div class="product-card">
  <h4>{{ product.name }}</h4>
  <p>${{ product.price }}</p>
</div>
{% endcache %}
```

### Low-Level Caching

```python
from django.core.cache import cache
from django.db.models import Count

def get_featured_products():
    """Featured mahsulotlarni kesh bilan olish"""
    cache_key = 'featured_products'
    products = cache.get(cache_key)

    if products is None:
        products = list(Product.objects.filter(
            is_featured=True,
            status='published'
        ).select_related('category')[:10])
        cache.set(cache_key, products, timeout=60 * 15)

    return products

def get_category_stats():
    """Kategoriya statistikasini kesh bilan olish"""
    cache_key = 'category_stats'
    stats = cache.get(cache_key)

    if stats is None:
        stats = list(Category.objects.annotate(
            product_count=Count('products'),
            avg_price=Avg('products__price')
        ).filter(product_count__gt=0))
        cache.set(cache_key, stats, timeout=60 * 60)

    return stats

# Keshni o'chirish
def clear_product_cache():
    cache.delete('featured_products')
    cache.delete_many(['category_stats', 'product_list'])
    cache.clear()  # Barcha keshlarni tozalash (ehtiyotkorlik bilan)
```

### QuerySet Caching

```python
from django.core.cache import cache

class ProductQuerySet:
    @staticmethod
    def get_cached_queryset(key, queryset_func, timeout=300):
        """QuerySetni kesh bilan olish"""
        result = cache.get(key)
        if result is None:
            result = queryset_func()
            cache.set(key, result, timeout)
        return result

# Ishlatish
def get_popular_products():
    return ProductQuerySet.get_cached_queryset(
        'popular_products',
        lambda: list(Product.objects.filter(
            status='published'
        ).order_by('-views')[:20]),
        timeout=60 * 5
    )
```

### Cache Invalidation - Keshni Yangilash

```python
# signals.py - Ma'lumot o'zgarganda keshlarni tozalash
from django.db.models.signals import post_save, pre_delete
from django.core.cache import cache

@receiver(post_save, sender=Product)
def invalidate_product_cache(sender, instance, **kwargs):
    cache.delete('featured_products')
    cache.delete(f'product_detail_{instance.slug}')
    cache.delete_pattern('product_list_*')

@receiver(pre_delete, sender=Product)
def invalidate_product_cache_on_delete(sender, instance, **kwargs):
    cache.delete(f'product_detail_{instance.slug}')
    cache.delete('featured_products')

# custom invalidate
def invalidate_whole_cache():
    cache.clear()
```

---

## 13. TESTING

**Inglizcha:** Django provides a testing framework based on Python's unittest module that makes it easy to write and run tests.

**O'zbekcha:** Django Python'ning unittest moduliga asoslangan test framework'ini taqdim etadi, bu test yozish va ishga tushirishni osonlashtiradi.

### Model Testlari

```python
# tests.py - Model testlari
from django.test import TestCase
from django.core.exceptions import ValidationError
from django.contrib.auth import get_user_model
from .models import Product, Category, Order

User = get_user_model()

class ProductModelTest(TestCase):
    """Mahsulot modeli testlari"""

    def setUp(self):
        """Testdan oldin ma'lumotlar yaratish"""
        self.category = Category.objects.create(
            name='Test Kategoriya',
            slug='test-category'
        )
        self.product = Product.objects.create(
            name='Test Mahsulot',
            slug='test-product',
            category=self.category,
            price=99.99,
            stock=10,
            status='published'
        )

    def test_product_creation(self):
        """Mahsulot yaratish testi"""
        self.assertEqual(self.product.name, 'Test Mahsulot')
        self.assertEqual(self.product.price, 99.99)
        self.assertTrue(self.product.in_stock)
        self.assertEqual(self.product.status, 'published')

    def test_product_str(self):
        """Str metodi testi"""
        self.assertEqual(str(self.product), 'Test Mahsulot')

    def test_product_absolute_url(self):
        """Absolute URL testi"""
        expected_url = f'/products/{self.product.slug}/'
        self.assertEqual(self.product.get_absolute_url(), expected_url)

    def test_product_validation(self):
        """Validatsiya testi"""
        with self.assertRaises(ValidationError):
            product = Product(
                name='',
                category=self.category,
                price=-10,
            )
            product.full_clean()

    def test_product_queryset(self):
        """QuerySet testlari"""
        # Filter test
        products = Product.objects.filter(status='published')
        self.assertEqual(products.count(), 1)

        # Search test
        products = Product.objects.filter(name__icontains='Test')
        self.assertEqual(products.count(), 1)

        # Exclude test
        products = Product.objects.exclude(status='draft')
        self.assertEqual(products.count(), 1)
```

### View Testlari

```python
class ProductViewTest(TestCase):
    """View testlari"""

    def setUp(self):
        """Test ma'lumotlari"""
        self.user = User.objects.create_user(
            username='testuser',
            password='testpass123',
            email='test@example.com'
        )
        self.category = Category.objects.create(
            name='Test Kategoriya',
            slug='test-category'
        )
        self.product = Product.objects.create(
            name='Test Mahsulot',
            slug='test-product',
            category=self.category,
            price=99.99,
            stock=10,
            status='published'
        )
        self.client.login(username='testuser', password='testpass123')

    def test_product_list_view(self):
        """Mahsulotlar ro'yxati view testi"""
        response = self.client.get('/products/')
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'shop/product_list.html')
        self.assertContains(response, 'Test Mahsulot')

    def test_product_detail_view(self):
        """Mahsulot detallari view testi"""
        response = self.client.get(f'/products/{self.product.slug}/')
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'shop/product_detail.html')
        self.assertContains(response, 'Test Mahsulot')
        self.assertContains(response, '$99.99')

    def test_product_search(self):
        """Qidiruv testi"""
        response = self.client.get('/products/?q=Test')
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, 'Test Mahsulot')

        response = self.client.get('/products/?q=NotFound')
        self.assertEqual(response.status_code, 200)
        self.assertNotContains(response, 'Test Mahsulot')

    def test_product_pagination(self):
        """Paginatsiya testi"""
        # 25 ta mahsulot yaratish
        for i in range(25):
            Product.objects.create(
                name=f'Product {i}',
                slug=f'product-{i}',
                category=self.category,
                price=10.00 + i,
                stock=10,
                status='published'
            )

        response = self.client.get('/products/')
        self.assertEqual(response.status_code, 200)
        self.assertEqual(len(response.context['products']), 20)  # 20 per page

        response = self.client.get('/products/?page=2')
        self.assertEqual(response.status_code, 200)
        self.assertEqual(len(response.context['products']), 6)  # Qolganlari
```

### Form Testlari

```python
class ProductFormTest(TestCase):
    """Forma testlari"""

    def setUp(self):
        self.category = Category.objects.create(
            name='Test Kategoriya',
            slug='test-category'
        )

    def test_valid_product_form(self):
        """Valid forma testi"""
        form_data = {
            'name': 'Yangi Mahsulot',
            'slug': 'yangi-mahsulot',
            'category': self.category.id,
            'price': 199.99,
            'stock': 20,
            'description': 'Test tavsif',
            'status': 'published'
        }
        form = ProductForm(data=form_data)
        self.assertTrue(form.is_valid())

    def test_invalid_product_form(self):
        """Invalid forma testi"""
        form_data = {
            'name': '',  # Bo'sh
            'price': -10,  # Manfiy
            'stock': 'invalid',  # Noto'g'ri tip
        }
        form = ProductForm(data=form_data)
        self.assertFalse(form.is_valid())
        self.assertIn('name', form.errors)
        self.assertIn('price', form.errors)

    def test_form_save(self):
        """Formani saqlash testi"""
        form_data = {
            'name': 'Saqlanadigan Mahsulot',
            'slug': 'saqlanadigan-mahsulot',
            'category': self.category.id,
            'price': 299.99,
            'stock': 30,
            'description': 'Test tavsif',
            'status': 'published'
        }
        form = ProductForm(data=form_data)
        self.assertTrue(form.is_valid())
        product = form.save()
        self.assertEqual(product.name, 'Saqlanadigan Mahsulot')
        self.assertEqual(product.price, 299.99)
```

### API Testlari

```python
from django.test import Client
import json

class APITest(TestCase):
    """API testlari"""

    def setUp(self):
        self.client = Client()
        self.user = User.objects.create_user(
            username='testuser',
            password='testpass123'
        )
        self.product = Product.objects.create(
            name='API Mahsulot',
            slug='api-product',
            category=Category.objects.create(name='API', slug='api'),
            price=99.99,
            stock=10
        )

    def test_product_api(self):
        """Mahsulot API testi"""
        response = self.client.get('/api/products/')
        self.assertEqual(response.status_code, 200)

        data = json.loads(response.content)
        self.assertIsInstance(data, list)
        self.assertTrue(len(data) > 0)
        self.assertEqual(data[0]['name'], 'API Mahsulot')

    def test_product_api_with_auth(self):
        """Autentifikatsiya bilan API testi"""
        self.client.login(username='testuser', password='testpass123')
        response = self.client.post('/api/products/', {
            'name': 'Yangi API Mahsulot',
            'price': 149.99
        })
        self.assertEqual(response.status_code, 201)

    def test_product_api_without_auth(self):
        """Autentifikatsiyasiz API testi"""
        response = self.client.post('/api/products/', {
            'name': 'Yangi API Mahsulot',
            'price': 149.99
        })
        self.assertEqual(response.status_code, 401)  # Unauthorized
```

### Test Buyruqlari

```bash
# Barcha testlarni ishga tushirish
python manage.py test

# Aniq ilova testlari
python manage.py test shop

# Aniq fayl testlari
python manage.py test shop.tests

# Aniq test klass
python manage.py test shop.tests.ProductModelTest

# Aniq test metodi
python manage.py test shop.tests.ProductModelTest.test_product_creation

# Parallel test
python manage.py test --parallel

# Test coverage
pip install coverage
coverage run manage.py test shop
coverage report -m
coverage html  # HTML report yaratish
```

---

## 14. XAVFSIZLIK

**Inglizcha:** Django provides built-in protection against common web security threats like CSRF, XSS, SQL injection, and clickjacking.

**O'zbekcha:** Django CSRF, XSS, SQL injection va clickjacking kabi keng tarqalgan web xavfsizlik tahdidlariga qarshi o'rnatilgan himoyani taqdim etadi.

### Xavfsizlik Sozlamalari

```python
# settings.py - Xavfsizlik sozlamalari
# HTTPS
SECURE_SSL_REDIRECT = True
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SECURE_HSTS_SECONDS = 31536000  # 1 yil
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True

# Cookie
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = 'Strict'

CSRF_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True
CSRF_COOKIE_SAMESITE = 'Strict'

# X-Frame-Options
X_FRAME_OPTIONS = 'DENY'

# Security headers
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
SECURE_REFERRER_POLICY = 'same-origin'

# Password validation
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
        'OPTIONS': {
            'min_length': 9,
        }
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]

# CSRF trusted origins
CSRF_TRUSTED_ORIGINS = [
    'https://myshop.com',
    'https://www.myshop.com',
]
```

### XSS (Cross-Site Scripting) Himoyasi

```python
# Django avtomatik ravishda XSS dan himoya qiladi
# Template'da
{{ user_input }}  # Avtomatik escape qilinadi

# Xavfsiz HTML (xavfli)
{{ user_input|safe }}  # XSS xavfi bor - ishlatmang!

# Django 5.2 da admin URLField link sifatida renderlanadi
```

### CSRF Himoyasi

```html
<!-- Formalarda CSRF token -->
<form method="post">
  {% csrf_token %}
  <!-- ... -->
</form>
```

```python
# AJAX uchun CSRF
from django.views.decorators.csrf import csrf_exempt, csrf_protect

@csrf_exempt  # CSRF himoyasini o'chirish (xavfli!)
def webhook_view(request):
    # ...
    pass

@csrf_protect  # CSRF himoyasini majburlash
def sensitive_view(request):
    # ...
    pass
```

### SQL Injection Himoyasi

```python
# Xavfsiz (Django ORM)
Product.objects.filter(name=user_input)  # Avtomatik escape

# Xavfli (Raw SQL)
Product.objects.raw(f"SELECT * FROM shop_product WHERE name='{user_input}'")

# Xavfsiz Raw SQL
Product.objects.raw("SELECT * FROM shop_product WHERE name=%s", [user_input])
```

### Rate Limiting

```python
# Custom rate limiting middleware
from django.core.cache import cache
from django.http import HttpResponse

class RateLimitMiddleware:
    """So'rovlar cheklovchi middleware"""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        # IP manzil bo'yicha cheklash
        ip = request.META.get('REMOTE_ADDR')
        key = f'rate_limit_{ip}'

        # 1 daqiqada 100 ta so'rov
        count = cache.get(key, 0)
        if count >= 100:
            return HttpResponse('Too many requests', status=429)

        cache.set(key, count + 1, 60)
        return self.get_response(request)
```

### Content Security Policy

```python
# CSP middleware
class CSPMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)
        response['Content-Security-Policy'] = (
            "default-src 'self'; "
            "img-src 'self' https://*.cdn.com; "
            "script-src 'self' 'unsafe-inline'; "
            "style-src 'self' 'unsafe-inline'; "
            "font-src 'self' https://fonts.googleapis.com; "
            "connect-src 'self' https://api.myshop.com; "
        )
        return response
```

---

## 15. INTERNATIONALIZATION

**Inglizcha:** Internationalization (i18n) allows Django applications to support multiple languages and regional formats.

**O'zbekcha:** Internationalization (i18n) Django ilovalariga bir nechta tillarni va mintaqaviy formatlarni qo'llab-quvvatlash imkonini beradi.

### Sozlamalar

```python
# settings.py
LANGUAGE_CODE = 'uz'
LANGUAGES = [
    ('uz', 'O\'zbekcha'),
    ('ru', 'Русский'),
    ('en', 'English'),
]

USE_I18N = True
USE_L10N = True
USE_TZ = True

TIME_ZONE = 'Asia/Tashkent'

LOCALE_PATHS = [
    BASE_DIR / 'locale',
]
```

### Translation - Tarjima

```python
# views.py
from django.utils.translation import gettext as _
from django.utils.translation import gettext_lazy as _lazy

def product_list(request):
    title = _("Mahsulotlar ro'yxati")  # Tarjima qilish
    message = _("Sizning profilingiz %(username)s") % {'username': request.user.username}
    context = {
        'title': title,
        'message': message,
        'welcome': _lazy("Xush kelibsiz!"),  # Lazy tarjima
    }
    return render(request, 'shop/product_list.html', context)

# Modelda
class Product(models.Model):
    name = models.CharField(_lazy("Mahsulot nomi"), max_length=200)
    description = models.TextField(_lazy("Tavsif"))
```

```html
<!-- Template'da tarjima -->
{% load i18n %}

<h1>{% trans "Mahsulotlar" %}</h1>
<p>
  {% blocktrans with name=product.name %}Mahsulot: {{ name }}{% endblocktrans %}
</p>

<!-- Plural -->
{% blocktrans count count=products.count %} 1 ta mahsulot {% plural %} {{ count
}} ta mahsulot {% endblocktrans %}
```

### Tarjima Fayllar Yaratish

```bash
# POT fayl yaratish
python manage.py makemessages -l uz
python manage.py makemessages -l ru
python manage.py makemessages -l en

# PO faylni tahrirlash va MO yaratish
python manage.py compilemessages

# Barcha tillar uchun
python manage.py makemessages --all
python manage.py compilemessages
```

### URL larda Til

```python
# urls.py - Til URL'da
from django.urls import path, include
from django.conf.urls.i18n import i18n_patterns

urlpatterns = [
    path('i18n/', include('django.conf.urls.i18n')),
]

urlpatterns += i18n_patterns(
    path('', include('shop.urls')),
    path('admin/', admin.site.urls),
)

# Til o'zgartirish
from django.utils.translation import activate
from django.http import HttpResponseRedirect

def set_language(request):
    lang = request.GET.get('lang')
    if lang in ['uz', 'ru', 'en']:
        activate(lang)
        request.session['django_language'] = lang
    return HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'))
```

---

## 16. ASINXRON QO'LLAB-QUVVATLASH

**Inglizcha:** Django supports asynchronous views and ORM operations for improved performance with I/O-bound tasks.

**O'zbekcha:** Django I/O bilan bog'liq vazifalarda yaxshi ishlash uchun asinxron view va ORM operatsiyalarini qo'llab-quvvatlaydi.

### Asinxron Views

```python
# views.py - Asinxron view
from django.http import JsonResponse
from django.core.paginator import Paginator
import asyncio

async def async_product_list(request):
    """Asinxron mahsulotlar ro'yxati"""
    # Asinxron ORM
    products = await Product.objects.filter(status='published').select_related('category').all()

    # Asinxron bo'lmagan operatsiyalarni asinxron qilish
    paginator = Paginator(products, 20)
    page = await paginator.aget_page(request.GET.get('page', 1))

    return JsonResponse({
        'results': [
            {'id': p.id, 'name': p.name, 'price': str(p.price)}
            for p in page
        ],
        'total': paginator.count,
        'has_next': page.has_next(),
    })

# Asinxron metodlar
class Product(models.Model):
    # Asinxron saqlash
    async def asave(self, *args, **kwargs):
        # ...
        return await super().asave(*args, **kwargs)

    # Asinxron o'chirish
    async def adelete(self, *args, **kwargs):
        # ...
        return await super().adelete(*args, **kwargs)

    # Asinxron yangilash
    async def arefresh_from_db(self, *args, **kwargs):
        return await super().arefresh_from_db(*args, **kwargs)
```

### Asinxron ORM

```python
# Asinxron QuerySet
from django.db import models

class ProductQuerySet(models.QuerySet):
    # Asinxron metodlar
    async def aget(self, *args, **kwargs):
        return await super().aget(*args, **kwargs)

    async def aexists(self, *args, **kwargs):
        return await super().aexists(*args, **kwargs)

    async def acount(self, *args, **kwargs):
        return await super().acount(*args, **kwargs)

class Product(models.Model):
    objects = ProductQuerySet.as_manager()

# Ishlatish
product = await Product.objects.aget(id=1)
exists = await Product.objects.filter(status='published').aexists()
count = await Product.objects.filter(is_featured=True).acount()
```

### Celery - Asinxron Vazifalar

```python
# tasks.py
from celery import shared_task
from django.core.mail import send_mail

@shared_task
def send_order_confirmation_email(order_id):
    """Buyurtma tasdiqlash emaili jo'natish"""
    from .models import Order
    try:
        order = Order.objects.get(id=order_id)
        send_mail(
            subject='Buyurtma tasdiqlandi',
            message=f'Sizning #{order.id} buyurtmangiz qabul qilindi',
            from_email='admin@myshop.com',
            recipient_list=[order.user.email],
        )
        return f'Email sent for order {order.id}'
    except Order.DoesNotExist:
        return f'Order {order_id} not found'

@shared_task
def process_products_bulk():
    """Ko'p sonli mahsulotlarni qayta ishlash"""
    products = Product.objects.filter(status='pending')
    for product in products:
        # Qayta ishlash logikasi
        pass
    return f'Processed {products.count()} products'

# Celery konfiguratsiyasi
# settings.py
CELERY_BROKER_URL = 'redis://localhost:6379/0'
CELERY_RESULT_BACKEND = 'redis://localhost:6379/0'
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
CELERY_TIMEZONE = 'Asia/Tashkent'

# Ishlatish
from .tasks import send_order_confirmation_email

def order_completed(order_id):
    send_order_confirmation_email.delay(order_id)  # Asinxron
```

---

## 17. PERFORMANCE OPTIMIZATSIYA

**Inglizcha:** Performance optimization techniques help reduce response times and improve scalability.

**O'zbekcha:** Performance optimizatsiya usullari javob vaqtlarini kamaytirish va skalabilite'ni yaxshilashga yordam beradi.

### ORM Optimizatsiya

```python
# ---------- SELECT_RELATED (Foreign Keys)  ----------
# N+1 problem - YOMON
products = Product.objects.all()
for product in products:
    print(product.category.name)  # Har bir mahsulot uchun alohida query

# YAXSHI - select_related
products = Product.objects.select_related('category').all()
for product in products:
    print(product.category.name)  # Bitta query

# ---------- PREFETCH_RELATED (ManyToMany)  ----------
# YOMON
products = Product.objects.all()
for product in products:
    for tag in product.tags.all():  # Har bir mahsulot uchun alohida query
        print(tag.name)

# YAXSHI - prefetch_related
products = Product.objects.prefetch_related('tags').all()
for product in products:
    for tag in product.tags.all():  # Bitta query
        print(tag.name)

# ---------- ONLY / DEFER ----------
# Faqat kerakli fieldlar
products = Product.objects.only('id', 'name', 'price').all()

# Katta fieldlarni kechiktirish
products = Product.objects.defer('description', 'image').all()

# ---------- BULK OPERATIONS  ----------
# YOMON
for i in range(1000):
    Product.objects.create(name=f'Product {i}', price=10)

# YAXSHI - Bulk create
Product.objects.bulk_create([
    Product(name=f'Product {i}', price=10)
    for i in range(1000)
], batch_size=100)

# Bulk update
products = Product.objects.filter(stock=0)[:100]
for product in products:
    product.status = 'out_of_stock'
Product.objects.bulk_update(products, ['status'], batch_size=50)

# Bulk delete
Product.objects.filter(stock=0).delete()  # Bitta query
```

### Database Indexlar

```python
# models.py
class Product(models.Model):
    name = models.CharField(max_length=200, db_index=True)  # Index
    slug = models.SlugField(unique=True)  # Unique = index
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        indexes = [
            models.Index(fields=['category', 'price']),
            models.Index(fields=['status', 'created_at']),
            models.Index(fields=['-created_at']),  # Descending
            models.Index(
                fields=['category', 'status', 'price'],
                name='category_status_price_idx'
            ),
        ]

# Migratsiya yaratish
# python manage.py makemigrations
# python manage.py migrate
```

### Query Optimizatsiya

```python
# Count vs len
# YOMON
count = len(Product.objects.all())  # Barcha ma'lumotlarni yuklaydi

# YAXSHI
count = Product.objects.count()  # COUNT(*) query

# Exists
# YOMON
if Product.objects.filter(slug=slug):
    pass  # Barcha ma'lumotlarni yuklaydi

# YAXSHI
if Product.objects.filter(slug=slug).exists():  # EXISTS query
    pass

# Values/ValuesList
# YAXSHI
products = Product.objects.filter(status='published').values('id', 'name', 'price')
# SELECT id, name, price ... - faqat kerakli fieldlar
```

### Template Optimizatsiya

```html
<!-- Cache template fragments -->
{% load cache %} {% cache 600 sidebar request.user.id %}
<!-- Og'ir hisob-kitoblar -->
{% endcache %}

<!-- Python logging (Django 5.2)  -->
```

### Logging

```python
# settings.py
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {process:d} {thread:d} {message}',
            'style': '{',
        },
        'simple': {
            'format': '{levelname} {message}',
            'style': '{',
        },
    },
    'handlers': {
        'file': {
            'level': 'INFO',
            'class': 'logging.FileHandler',
            'filename': 'django.log',
            'formatter': 'verbose',
        },
        'console': {
            'level': 'INFO',
            'class': 'logging.StreamHandler',
            'formatter': 'simple',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['console'],
            'level': 'INFO',
            'propagate': True,
        },
        'shop': {
            'handlers': ['file', 'console'],
            'level': 'DEBUG',
        },
    },
}
```

---

## 18. GEODJANGO

**Inglizcha:** GeoDjango is a geographic web framework that supports spatial data and GIS operations.

**O'zbekcha:** GeoDjango - bu fazoviy ma'lumotlar va GIS operatsiyalarini qo'llab-quvvatlaydigan geografik web framework.

### Sozlamalar

```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.gis',
    # ...
]

# PostgreSQL + PostGIS
DATABASES = {
    'default': {
        'ENGINE': 'django.contrib.gis.db.backends.postgis',
        'NAME': 'mydatabase',
        'USER': 'myuser',
        'PASSWORD': 'mypassword',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

# Support: PostGIS 3.0+ (Django 5.2 dan)
# Support: GDAL 3.0+ (Django 5.2 dan)
```

### Geographic Models

```python
from django.contrib.gis.db import models
from django.contrib.gis.geos import Point, Polygon, MultiPolygon

class Location(models.Model):
    """Joylashuv modeli"""
    name = models.CharField(max_length=100)
    point = models.PointField(srid=4326, geography=True)  # WGS84
    address = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        indexes = [
            models.Index(fields=['point']),
        ]

class Region(models.Model):
    """Hudud modeli"""
    name = models.CharField(max_length=100)
    polygon = models.PolygonField(srid=4326)
    multi_polygon = models.MultiPolygonField(srid=4326, blank=True, null=True)
    center = models.PointField(srid=4326)

    def __str__(self):
        return self.name
```

### Geographic Queries

```python
from django.contrib.gis.geos import Point
from django.contrib.gis.db.models.functions import Distance, Area, Centroid
from .models import Location

# ---------- DISTANCE ----------
# 10km ichidagi joylar
my_location = Point(69.2401, 41.2995, srid=4326)  # Toshkent
nearby = Location.objects.filter(
    point__distance_lte=(my_location, 10000)  # 10 km
)

# Masofa bilan tartiblash
locations = Location.objects.annotate(
    distance=Distance('point', my_location)
).filter(distance__lte=10000).order_by('distance')

# ---------- BOUNDING BOX ----------
# Bounding box ichidagi joylar
from django.contrib.gis.geos import Polygon
bbox = Polygon.from_bbox((69.0, 41.0, 70.0, 42.0))
locations = Location.objects.filter(point__within=bbox)

# ---------- AREA (Django 5.2 da yangi)  ----------
# Hudud maydoni
regions = Region.objects.annotate(
    area=Area('polygon')
).order_by('-area')

# ---------- COVERED BY (Django 5.2 da yangi)  ----------
# MySQL uchun coveredby va covers lookuplari qo'shildi
```

### GeoJSON API

```python
from django.http import JsonResponse
from django.contrib.gis.geos import GEOSGeometry

def geojson_locations(request):
    """GeoJSON formatda joylar"""
    locations = Location.objects.all()
    features = []

    for loc in locations:
        features.append({
            'type': 'Feature',
            'geometry': json.loads(loc.point.geojson),
            'properties': {
                'id': loc.id,
                'name': loc.name,
                'address': loc.address,
            }
        })

    return JsonResponse({
        'type': 'FeatureCollection',
        'features': features,
    })
```

---

## 19. DJANGO REST FRAMEWORK

**Inglizcha:** Django REST Framework (DRF) is a powerful toolkit for building Web APIs.

**O'zbekcha:** Django REST Framework (DRF) - bu Web API lar qurish uchun kuchli vositalar to'plami.

### O'rnatish

```bash
pip install djangorestframework
pip install djangorestframework-simplejwt  # JWT uchun
```

```python
# settings.py
INSTALLED_APPS = [
    'rest_framework',
    'rest_framework.authtoken',
]

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
        'rest_framework.authentication.SessionAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticatedOrReadOnly',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
    ],
}
```

### Serializers - Serializatorlar

```python
# serializers.py
from rest_framework import serializers
from .models import Product, Category, Review

class CategorySerializer(serializers.ModelSerializer):
    """Kategoriya serializatori"""
    product_count = serializers.IntegerField(read_only=True)

    class Meta:
        model = Category
        fields = ['id', 'name', 'slug', 'product_count']
        read_only_fields = ['id', 'product_count']

class ReviewSerializer(serializers.ModelSerializer):
    """Sharh serializatori"""
    user = serializers.StringRelatedField(read_only=True)

    class Meta:
        model = Review
        fields = ['id', 'user', 'product', 'rating', 'comment', 'created_at']
        read_only_fields = ['id', 'user', 'created_at']

class ProductSerializer(serializers.ModelSerializer):
    """Mahsulot serializatori"""
    category = CategorySerializer(read_only=True)
    category_id = serializers.PrimaryKeyRelatedField(
        queryset=Category.objects.all(),
        source='category',
        write_only=True
    )
    reviews = ReviewSerializer(many=True, read_only=True)
    average_rating = serializers.DecimalField(max_digits=3, decimal_places=2, read_only=True)
    in_stock = serializers.BooleanField(read_only=True)

    class Meta:
        model = Product
        fields = [
            'id', 'name', 'slug', 'category', 'category_id',
            'price', 'stock', 'description', 'image', 'status',
            'is_featured', 'tags', 'created_at', 'updated_at',
            'reviews', 'average_rating', 'in_stock'
        ]
        read_only_fields = ['id', 'created_at', 'updated_at']
```

### API Views

```python
# views_api.py
from rest_framework import viewsets, generics, permissions
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.filters import SearchFilter, OrderingFilter
from django_filters.rest_framework import DjangoFilterBackend
from .models import Product, Category
from .serializers import ProductSerializer, CategorySerializer

class ProductViewSet(viewsets.ModelViewSet):
    """Mahsulot API ViewSet"""
    queryset = Product.objects.filter(status='published').select_related('category')
    serializer_class = ProductSerializer
    filter_backends = [DjangoFilterBackend, SearchFilter, OrderingFilter]
    filterset_fields = ['category', 'status', 'is_featured']
    search_fields = ['name', 'description']
    ordering_fields = ['price', 'created_at', 'stock']
    ordering = ['-created_at']

    def get_permissions(self):
        """Ruxsatlar"""
        if self.action in ['create', 'update', 'partial_update', 'destroy']:
            return [permissions.IsAuthenticated()]
        return [permissions.AllowAny()]

    @action(detail=True, methods=['post'])
    def add_review(self, request, pk=None):
        """Mahsulotga sharh qo'shish"""
        product = self.get_object()
        serializer = ReviewSerializer(data=request.data, context={'request': request})
        if serializer.is_valid():
            serializer.save(product=product, user=request.user)
            return Response(serializer.data, status=201)
        return Response(serializer.errors, status=400)

    @action(detail=False, methods=['get'])
    def featured(self, request):
        """Featured mahsulotlar"""
        products = self.get_queryset().filter(is_featured=True)[:10]
        serializer = self.get_serializer(products, many=True)
        return Response(serializer.data)

class CategoryListView(generics.ListAPIView):
    """Kategoriyalar ro'yxati"""
    queryset = Category.objects.annotate(product_count=Count('products'))
    serializer_class = CategorySerializer
    permission_classes = [permissions.AllowAny]
```

### API URL

```python
# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views_api import ProductViewSet, CategoryListView

router = DefaultRouter()
router.register(r'products', ProductViewSet, basename='product')

urlpatterns = [
    path('api/', include(router.urls)),
    path('api/categories/', CategoryListView.as_view(), name='api-categories'),
    path('api-auth/', include('rest_framework.urls')),
]
```

### Authentication JWT

```python
# urls.py
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
]

# Ishlatish
# POST /api/token/
# {"username": "user", "password": "pass"}
# Response: {"access": "...", "refresh": "..."}
```

---

## 20. PRODUCTIONGA TAYYORLASH

**Inglizcha:** Deploying Django to production requires proper configuration for security, performance, and stability.

**O'zbekcha:** Django'ni production ga chiqarish xavfsizlik, ishlash va barqarorlik uchun to'g'ri konfiguratsiyani talab qiladi.

### Environment Variables - Muhit O'zgaruvchilari

```bash
# .env fayl
SECRET_KEY=your-secret-key
DEBUG=False
ALLOWED_HOSTS=myshop.com,www.myshop.com
DATABASE_URL=postgres://user:pass@localhost:5432/dbname
REDIS_URL=redis://localhost:6379/1
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-password
```

```python
# settings.py - Environment variables
import os
from dotenv import load_dotenv

load_dotenv()

SECRET_KEY = os.getenv('SECRET_KEY')
DEBUG = os.getenv('DEBUG', 'False') == 'True'

ALLOWED_HOSTS = os.getenv('ALLOWED_HOSTS', '').split(',')

# Database
import dj_database_url
DATABASES = {
    'default': dj_database_url.config(
        default='sqlite:///db.sqlite3',
        conn_max_age=600,
        conn_health_checks=True,
    )
}
```

### Production Settings

```python
# settings_prod.py - Production sozlamalari
from .settings import *

DEBUG = False
ALLOWED_HOSTS = ['myshop.com', 'www.myshop.com']

# HTTPS
SECURE_SSL_REDIRECT = True
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

# Static files
STATIC_ROOT = '/var/www/myshop/static/'
MEDIA_ROOT = '/var/www/myshop/media/'

# Caching
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': os.getenv('REDIS_URL'),
        'TIMEOUT': 300,
    }
}

# Email
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = os.getenv('EMAIL_HOST')
EMAIL_PORT = int(os.getenv('EMAIL_PORT', 587))
EMAIL_HOST_USER = os.getenv('EMAIL_HOST_USER')
EMAIL_HOST_PASSWORD = os.getenv('EMAIL_HOST_PASSWORD')
EMAIL_USE_TLS = True
DEFAULT_FROM_EMAIL = 'admin@myshop.com'

# Logging
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'ERROR',
            'class': 'logging.FileHandler',
            'filename': '/var/log/django/error.log',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'ERROR',
            'propagate': True,
        },
    },
}

# Security
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
X_FRAME_OPTIONS = 'DENY'
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_REFERRER_POLICY = 'same-origin'
```

### Static Files Collection

```bash
# Static fayllarni yig'ish
python manage.py collectstatic --noinput

# Media fayllar uchun
# nginx yoki CDN dan foydalanish
```

### Gunicorn + Nginx

```bash
# Gunicorn o'rnatish
pip install gunicorn

# Gunicorn ishga tushirish
gunicorn myproject.wsgi:application --workers 4 --bind 0.0.0.0:8000

# Systemd service fayl
# /etc/systemd/system/myproject.service
[Unit]
Description=myproject
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/myproject
ExecStart=/var/www/myproject/venv/bin/gunicorn --workers 4 --bind 0.0.0.0:8000 myproject.wsgi:application

[Install]
WantedBy=multi-user.target
```

### Nginx Konfiguratsiyasi

```nginx
# /etc/nginx/sites-available/myproject
server {
    listen 80;
    server_name myshop.com www.myshop.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name myshop.com www.myshop.com;

    # SSL
    ssl_certificate /etc/ssl/certs/myproject.pem;
    ssl_certificate_key /etc/ssl/private/myproject.key;

    # Static files
    location /static/ {
        alias /var/www/myproject/static/;
    }

    location /media/ {
        alias /var/www/myproject/media/;
    }

    # Django app
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Monitoring va Error Tracking

```python
# Sentry error tracking
pip install sentry-sdk

# settings.py
import sentry_sdk
from sentry_sdk.integrations.django import DjangoIntegration

sentry_sdk.init(
    dsn="https://your-dsn.sentry.io",
    integrations=[DjangoIntegration()],
    traces_sample_rate=1.0,
    send_default_pii=True,
)

# New Relic
# pip install newrelic
# newrelic-admin generate-config YOUR_LICENSE_KEY newrelic.ini
# newrelic-admin run-program gunicorn ...
```

### Performance Monitoring (Django 5.2)

```python
# Django 5.2 da yangi performance monitoring imkoniyatlari
# System checks, query monitoring, etc.
```

### Production Checklist

```markdown
## Production uchun tekshiruv ro'yxati

- [ ] SECRET_KEY environment variable'da
- [ ] DEBUG = False
- [ ] ALLOWED_HOSTS to'g'ri sozlangan
- [ ] HTTPS (SSL) yoqilgan
- [ ] Database migratsiyalari qo'llangan
- [ ] Static fayllar yig'ilgan (collectstatic)
- [ ] Caching sozlangan
- [ ] Email sozlamalari ishlayapti
- [ ] Logging sozlangan
- [ ] Error tracking (Sentry)
- [ ] Backup strategiyasi
- [ ] Monitoring (New Relic, Prometheus)
- [ ] Xavfsizlik headerlari
- [ ] Rate limiting
- [ ] Celery (agar ishlatilsa)
- [ ] Database indekslari
- [ ] CDN (agar foydalanilsa)
- [ ] Django 5.2 LTS qo'llab-quvvatlashi
```

---

## 📝 XULOSA

Django - bu kuchli va keng qamrovli web-framework bo'lib, unda sizga kerak bo'lgan deyarli barcha vositalar mavjud:

### Asosiy Xususiyatlar:

1. **Model-View-Template (MVT)** arxitekturasi
2. **Kuchli ORM** - ma'lumotlar bazasi bilan ishlash
3. **Avtomatik admin interfeysi**
4. **URL marshrutizatsiyasi**
5. **Forma va validatsiya**
6. **Autentifikatsiya va ruxsatlar**
7. **Template tizimi**
8. **Keshlash**
9. **Signallar**
10. **Migratsiyalar**

### Django 5.2 LTS (2025-2028) Yangiliklari:

- Composite Primary Keys
- Automatic models import in shell
- Async auth methods
- New form widgets (ColorInput, SearchInput, TelInput)
- BoundField customizatsiyasi
- ASGI/async support
- PostgreSQL 17+ support
- Python 3.10-3.14 support

### Professional Tavsiyalar:

- Doim environment variables dan foydalaning
- Production da DEBUG ni o'chiring
- Indexlarni to'g'ri qo'llang
- select_related va prefetch_related dan foydalaning
- Bulk operatsiyalardan foydalaning
- Keshlashni qo'llang
- Async/Celery dan foydalaning
- Test yozing
- Xavfsizlikka e'tibor bering
- Django 5.2 LTS dan foydalaning

---