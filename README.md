# my-shop
this explains my work day in python 
stock=10
shop=[ ]
prices=[ ]
total=0
while True:
    item=input("Enter item (or 'done' to stop): ")
    if item== "done" :
        break 
    if stock  <=0:
        print("OUT OF STOCK ! ")
        break 
    price=int(input("Enter price : ") )
    shop.append(item)
    
    total= total+price 
    stock=stock -1
    print("Stock left : ", stock)
print(shop)
print("Total", total)
if total >=50000:
    discount=total * 10 / 100
    final=total -discount
    print("Discount ! ", discount)
    print("Final to pay", final)
else :
    final=total 
    print("No discount, pay", total)
paid=int(input("Customer paid : ") )
change=paid -final
print ("change to give back: ", change)
if change <0 :
    print("Not enough money ! ")
else :
    print("Thank you, welcome again ! ")
