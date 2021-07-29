Welcome to the Tip-Calculator wiki!

`# Write a script that takes a dollar amount and recommennds a tip (15%, 18% and 20%)`<br>
`# Get a name`<br>
`name = input("What is you're name? ")`<br>
`print(name)`<br>
<br>
`total = int(float(input("What is you're bill sub-total? ").replace('$', '')))`<br>
`print(total)`<br>
<br>
`tip_15 = total * 0.15`<br>
`tip_18 = total * 0.18`<br>
`tip_20 = total * 0.20`<br>

`print(f"15% is ${tip_15:.2f}")`<br>
`print(f"18% is ${tip_18:.2f}")`<br>
`print(f"20% is ${tip_20:.2f}")`<br>