Inline Form Sets - just creates multiple django forms

Note there is parent-child relationship between customer and product.
So we want the parent or customer to add a product not an external form 
to select the product and the customer

Want to not create order on dashboard but we want to only do this through customer.

1. First delete create order on the dashboard.html
Remove:
			<a class="btn btn-primary  btn-sm btn-block" href="{% url 'createOrder' %}">Create Order</a>

2. Now update view and urls.py file

First in urls.py

change:
path('create_order/', views.createOrder, name="createOrder"),
To
path('create_order/<str:pk>/', views.createOrder, name="createOrder"),

Then in views.py
We will pass in pk of the customer
from
def createOrder(request):
to
def createOrder(request,pk):

And we can only access the view and url with an instance
So then under 
def createOrder(request,pk):

Put:
customer = Customer.objects.get(id=pk)

3. Then in customer.html

Change 
<a class="btn btn-outline-danger  btn-sm btn-block" href="">Delete Customer</a>

To

<a class="btn btn-outline-info  btn-sm btn-block" href="{% url 'createOrder' customer.id %}">Place Order</a>

Note that the customer is passed in from this function:
def customer(request,pk_test):

Refresh

4. So how do we prefill the info in the form? We need
to use the customer instance and pass it into the form in 
createOrder
so change:
form = OrderForm()
To
form = OrderForm(initial={'customer':customer})

5. Now for the inline formsets (creates mulitple forms from one form), 
in views.py add the following import:
from django.forms import inlineformset_factory

6. Then in createOrder view add:
OrderFormSet = inlineformset_factory(Customer, Order, fields={'product','status'} )



first needs parent model: Customer and the child model
and which fields we want to allow for child objects, and then
create the actual form. So delete form = ... var
and replace with 
formset = OrderFormSet(instance=customer)

then also change all references of form to formset

context = {'formset':formset}

Then in order_form.html change from temp_tag from form to formset

Final:

def createOrder(request, pk):
	OrderFormSet = inlineformset_factory(Customer, Order, fields=('product', 'status'), extra=10 )
	customer = Customer.objects.get(id=pk)
	formset = OrderFormSet(instance=customer)
	#form = OrderForm(initial={'customer':customer})
	if request.method == 'POST':
		#print('Printing POST:', request.POST)
		#form = OrderForm(request.POST)
		formset = OrderFormSet(request.POST, instance=customer)
		if formset.is_valid():
			formset.save()
			return redirect('/')

	context = {'form':formset}
	return render(request, 'accounts/order_form.html', context)


Note to not show the initial instances update:
formset = OrderFormSet(instance=customer)
with:
formset = OrderFormSet(queryset=Order.objects.none(),instance=customer)

7. Then in the order_form.html

add a list to show all the formsets

				{% csrf_token %}
				{{ form.management_form }}
				{% for field in form %}
					{{field}}
					<hr>
				{% endfor %}


Note: 				{{ form.management_form }}	saves it 
in a proper way		
***


Ref: https://www.youtube.com/watch?v=MRWFg30FmZQ&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=12
