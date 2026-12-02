# Clothes Sorter

A Java console program that reads a list of clothing items from a text file and sorts them by name, color, price or discount percentage.

## Input

`Clothes.txt` has one item per line: name, color, price and discount percentage.

```
T-shirt     Yellow  10  20,5
Jean        Blue    30  10,5
Jacket      Black   40  12,6
```

Discounts use a comma as the decimal separator, so run the program with a locale that reads numbers that way, such as Turkish (see below).

## Menu

| Option | Action |
| --- | --- |
| 1 | Sort by name |
| 2 | Sort by color |
| 3 | Sort by price |
| 4 | Sort by discount percentage |
| 5 | Print all items as a table |
| 6 | Exit |

Name and color are sorted alphabetically; price and discount are sorted with bubble sort.

## Running

Run from the `clothesSorter/` folder so the program finds `Clothes.txt`:

```bash
cd clothesSorter
javac -d out src/*.java
java -Duser.language=tr -Duser.country=TR -cp out Main
```

## Project structure

```
clothesSorter/
├── src/
│   ├── Main.java            # Console menu
│   └── ClothesSorter.java   # File reading, sorting and printing
└── Clothes.txt              # Sample data
```
