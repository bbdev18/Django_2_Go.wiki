1. Create a `user.html` page with and add to `urls.py`:

```html
{%  extends 'accounts/main.html' %}
{% block content %}
{%  include 'accounts/status.html' %}

<h3>User Profile</h3>

{% endblock content %}
```

```python
path('user/', views.userPage, name='user-page'),
```

2. Create file called `decorators.py`:

```python
from django.http import HttpResponse
from django.shortcuts import redirect 

def unauthenticated_user(view_func):
	def wrapper_func(request, *args,**kwargs):
		    if request.user.is_authenticated:
		        return redirect('home')
		    else:
		    	return view_func(request, *args,**kwargs)
	return wrapper_func


def allowed_users(allowed_rules=[]):
	def decorator(view_func):
		def wrapper_func(request, *args,**kwargs):

			group = None
			if request.user.groups.exists():
				group = request.user.groups.all()[0].name

			if group in allowed_rules:
				return view_func(request, *args,**kwargs)
			else:
				return HttpResponse("Not authorized to view page")


			print("working: ", allowed_rules)
			return view_func(request, *args,**kwargs)
		return wrapper_func
	return decorator

def admin_only(view_func):
	def wrapper_function(request, *args, **kwargs):
		group = None
		if request.user.groups.exists():
			group = request.user.groups.all()[0].name

		if group == 'customer':
			return redirect('user-page')

		if group == 'admin':
			return view_func(request, *args, **kwargs)

	return wrapper_function
```

3. In `views.py` update `is_authenticated` with decorators:

```python
from django.shortcuts import render, redirect
# multi forms
from django.forms import inlineformset_factory

# Create your views here.
from django.http import HttpResponse
from .models import *
from .forms import OrderForm, CreateUserForm
from .filters import OrderFilter

from django.contrib.auth.forms import UserCreationForm

from django.contrib import messages

from django.contrib.auth import authenticate, login, logout 

from django.contrib.auth.decorators import login_required

from django.contrib.auth.models import Group
from .decorators import *

@unauthenticated_user
def registerPage(request):

    form = CreateUserForm()

    if request.method == 'POST':
        form = CreateUserForm(request.POST)
        if form.is_valid():
            user = form.save()
            username = form.cleaned_data.get('username')
            # automatically adds user to a group
            group = Group.objects.get(name='customer')
            user.groups.add(group)
            Customer.objects.create(
                user=user,
                name=user.username,
                )
            messages.success(request,'Account was created for ' + user)
            return redirect('login')

    context = {'form':form}
    return render(request, 'accounts/register.html', context)


@unauthenticated_user
def loginPage(request):

    if request.method == 'POST':
        username = request.POST.get('username')
        #var username comes from html <input>
        password = request.POST.get('password')
        #var password comes from html <input>
        # must add csrf_token as any data that you 'get' needs csrf_token

        user = authenticate(request, username=username, password=password)

        if user is not None:
            login(request, user)
            return redirect('home')
        else:
            messages.info(request, 'Username or Password is incorrect')

    context = {}
    return render(request, 'accounts/login.html', context)

def logoutUser(request):
    logout(request)
    return redirect('login')

@login_required(login_url='login')
@allowed_users(allowed_rules=['admin'])
def home(request):
    orders = Order.objects.all()
    customers = Customer.objects.all()
    total_customers = customers.count()
    total_orders = orders.count()

    delivered = orders.filter(status='Delivered').count()
    pending = orders.filter(status='Pending').count()
    context = {'orders':orders, 'customers':customers,
    'total_orders':total_orders,'delivered':delivered,
    'pending':pending }

    return render(request, 'accounts/dashboard.html', context)

def userPage(request):
    context = {}
    return render(request, 'accounts/user.html',context)

@login_required(login_url='login')
@allowed_users(allowed_rules=['admin'])
def products(request):
    products = Product.objects.all()
    return render(request, 'accounts/products.html',{'products':products})

@login_required(login_url='login')
@allowed_users(allowed_rules=['admin'])
def customer(request, pk_test):
    customer = Customer.objects.get(id=pk_test)

    orders = customer.order_set.all()
    order_count = orders.count()

    myFilter = OrderFilter(request.GET, queryset=orders)
    orders = myFilter.qs

    context = {'customer':customer, 'orders':orders, 'order_count':order_count, 'myFilter':myFilter}

    return render(request, 'accounts/customer.html',context)

@login_required(login_url='login')
# pass in primary key of customer
@allowed_users(allowed_rules=['admin'])
def createOrder(request,pk):
    # inputs parents and childs and fields
    OrderFormSet = inlineformset_factory(Customer,Order, fields= ('product','status'),extra=10)
    #add
    customer = Customer.objects.get(id=pk)
    # note that we do not send this now to order_form.html, 
    #...since customer is already being sent to customer.html we can use it anywhere
    #...as I was thinking we should put customer in the context...but no we don't need to
    
    if request.method == 'POST':
        print('Printing POST:', request.POST)
        formset = OrderFormSet(request.POST, instance=customer)
        # form = OrderForm(request.POST)
        if formset.is_valid:
            formset.save()
            return redirect('/accounts/')
            # will send us back to dashboard

    formset = OrderFormSet(instance=customer)
    #comment out:
    #form = OrderForm(initial={'customer':customer})

    #changed
    context = {'formset':formset}
    return render(request,'accounts/order_form.html',context)

@login_required(login_url='login')
@allowed_users(allowed_rules=['admin'])
def updateOrder(request, pk):

    order = Order.objects.get(id=pk)
    form = OrderForm(instance=order)

    if request.method == 'POST':
        form = OrderForm(request.POST, instance=order)
        if form.is_valid:
            form.save()
            return redirect('/accounts/')

    context = {'form':form}
    return render(request,'accounts/order_form.html', context)

@login_required(login_url='login')
@allowed_users(allowed_rules=['admin'])
def deleteOrder(request, pk):
    order = Order.objects.get(id=pk)
    if request.method == "POST":
        order.delete()
        return redirect('/accounts/')
    context = {'item':order}
    return render(request, 'accounts/delete.html',context)

```

4. Restrict `navbar.html`:

```html
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      {% if request.user.is_staff %}
      <li class="nav-item active">
        <a class="nav-link" href="{% url 'home' %}">Dashboard</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="{% url 'products' %}">Products</a>
      </li>
      {% endif %}
    </ul>
  </div>
```