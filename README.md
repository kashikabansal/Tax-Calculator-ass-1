import numpy as np
import matplotlib.pyplot as plt

income = float(input("Enter Income: "))

def old(i):
    if i<=250000: return 0
    if i<=500000: return (i-250000)*0.05
    if i<=1000000: return 12500+(i-500000)*0.20
    return 112500+(i-1000000)*0.30

def new(i):
    if i<=300000: return 0
    if i<=600000: return (i-300000)*0.05
    if i<=900000: return 15000+(i-600000)*0.10
    if i<=1200000: return 45000+(i-900000)*0.15
    if i<=1500000: return 90000+(i-1200000)*0.20
    return 150000+(i-1500000)*0.30

old_tax = old(income)*1.04
new_tax = new(income)*1.04
flat_tax = income*0.20*1.04

print("\nOld:",round(old_tax,2))
print("New:",round(new_tax,2))
print("Flat:",round(flat_tax,2))
print("Best:",["Old","New","Flat"][np.argmin([old_tax,new_tax,flat_tax])])

x = np.linspace(1,income,100)
plt.plot(x,[old(i)*1.04 for i in x],label="Old")
plt.plot(x,[new(i)*1.04 for i in x],label="New")
plt.plot(x,x*0.20*1.04,label="Flat")
plt.legend(); plt.xlabel("Income"); plt.ylabel("Total Tax")
plt.show()

plt.plot(x,[old(i)*1.04/i for i in x],label="Old")
plt.plot(x,[new(i)*1.04/i for i in x],label="New")
plt.plot(x,[0.20*1.04]*100,label="Flat")
plt.legend(); plt.xlabel("Income"); plt.ylabel("Effective Rate")
plt.show()
