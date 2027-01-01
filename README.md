import random
#1=scissor,2=paper ,3=rock 
me = random.choice([1,2,3])
cat= input ("enter your choice(S,P,R):").lower()
dicto= {"s":1, "p":2, "r":3}
revdict={1:"scissor", 2:"paper", 3:"rock"}

you = dicto[cat]

print (f"i choose {revdict[me]}\nyou choose {revdict[you]}")

if(me ==you):
    print("IT'S A DRAW")
else:
    if(me==1 and you ==2):
       print("I WON!")
    elif(me==1 and you ==3):
        print("YOU WON!")
    elif(me==2 and you ==1):
         print("YOU WON!")
    elif(me ==2 and you ==3):
         print("I WON!")
    elif(me ==3 and you ==1):
         print("I WON!")
    elif(me ==3 and you ==2):
         print("YOU WON!")
    else:
        print("INVALID CODE")
