while True:
    a = int(input("Enter the first number:"))

    b = int(input("Enter the second number:"))

    print("What kind of operation do you want to perform? Press + for addition\nPress - for subtraction\nPress * for muliplication\nPress / for division")

    o = input("Enter Operation:")
    if o == "q":
        print("Exiting calculator. Goodbye!")
        break

    match o:
            case "+":
                print(f"The result is:{a + b}")
   
    
            case "-":
                print(f"The result is:{a - b}")
  

            case "*":
                print(f"The result is:{a * b}")

 
            case "/":
                print(f"The result is:{a / b}")

            case _:
              print(f"Press q to quit")
