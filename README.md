# DataStructure.ASSIGN_1
YEARS = []
CITIES = []
MATRIX = []
SENTINEL = None
def INSERT():
    dt = input("Enter Date (DD/MM/YYYY): ")
    city = input("Enter City: ")
    try:
        temp = float(input("Enter Temperature: "))
    except:
        print("Invalid temperature!")
        return
    parts = dt.split("/")
    if len(parts) != 3:
        print("Invalid Date Format!")
        return
    yr = int(parts[2])

    if yr not in YEARS:
        YEARS.append(yr)
        YEARS.sort()
    if city not in CITIES:
        CITIES.append(city)

    while len(MATRIX) < len(YEARS):
        MATRIX.append([SENTINEL] * len(CITIES))
    for r, row in enumerate(MATRIX):
        while len(row) < len(CITIES):
            row.append(SENTINEL)

    r, c = YEARS.index(yr), CITIES.index(city)
    if MATRIX[r][c] == SENTINEL:
        MATRIX[r][c] = []
    MATRIX[r][c].append({"date": dt, "city": city, "temperature": temp})
    print("Inserted!")
def DELETE():
    dt = input("Enter Date (DD/MM/YYYY): ")
    city = input("Enter City: ")

    parts = dt.split("/")
    if len(parts) != 3:
        print("Invalid Date Format!")
        return
    yr = int(parts[2])

    if yr not in YEARS or city not in CITIES:
        print("Record Not Found!")
        return

    r, c = YEARS.index(yr), CITIES.index(city)
    if MATRIX[r][c] == SENTINEL:
        print("No Records!")
        return

    before = len(MATRIX[r][c])
    MATRIX[r][c] = [rec for rec in MATRIX[r][c] if rec["date"] != dt]
    after = len(MATRIX[r][c])

    if after == 0:
        MATRIX[r][c] = SENTINEL
    if before == after:
        print("No Match Found.")
    else:
        print("Deleted!")

def RETRIEVE():
    city = input("Enter City: ")
    try:
        yr = int(input("Enter Year: "))
    except:
        print("Invalid Year!")
        return

    if yr not in YEARS or city not in CITIES:
        print("No Records Found!")
        return

    r, c = YEARS.index(yr), CITIES.index(city)
    if MATRIX[r][c] == SENTINEL:
        print("No Data!")
        return

    for rec in MATRIX[r][c]:
        print(f"{rec['date']}  -> {rec['temperature']}°C")

def POPULATE():
    demo = [
        ("01/01/2024", "Delhi", 15.5),
        ("02/01/2024", "Delhi", 16.0),
        ("01/01/2024", "Mumbai", 24.0),
        ("15/02/2023", "Delhi", 20.2),
        ("10/03/2025", "Chennai", 29.0)
    ]
    for d, c, t in demo:
        if c not in CITIES:
            CITIES.append(c)
        yr = int(d.split("/")[2])
        if yr not in YEARS:
            YEARS.append(yr)
    YEARS.sort()

    while len(MATRIX) < len(YEARS):
        MATRIX.append([SENTINEL] * len(CITIES))
    for r, row in enumerate(MATRIX):
        while len(row) < len(CITIES):
            row.append(SENTINEL)

    for d, c, t in demo:
        yr = int(d.split("/")[2])
        r, col = YEARS.index(yr), CITIES.index(c)
        if MATRIX[r][col] == SENTINEL:
            MATRIX[r][col] = []
        MATRIX[r][col].append({"date": d, "city": c, "temperature": t})
    print("Demo Loaded!")

def ROW_MAJOR():
    for r, yr in enumerate(YEARS):
        for c, ct in enumerate(CITIES):
            cell = MATRIX[r][c]
            if cell == SENTINEL:
                print(f"{yr}-{ct}: No Data")
            else:
                print(f"{yr}-{ct}: {cell}")

def COLUMN_MAJOR():
    for c, ct in enumerate(CITIES):
        for r, yr in enumerate(YEARS):
            cell = MATRIX[r][c]
            if cell == SENTINEL:
                print(f"{ct}-{yr}: No Data")
            else:
                print(f"{ct}-{yr}: {cell}")

def SPARSE():
    data = []
    for r, yr in enumerate(YEARS):
        for c, ct in enumerate(CITIES):
            if MATRIX[r][c] != SENTINEL:
                for rec in MATRIX[r][c]:
                    data.append((yr, ct, rec["date"], rec["temperature"]))
    if not data:
        print("No Data!")
    else:
        for item in data:
            print(item)

def COMPLEXITY():
    print("Insert: O(R+C)")
    print("Delete: O(R+C+M)")
    print("Retrieve: O(R+C+M)")
    print("Row/Col: O(R*C)")
    print("Space: O(R*C+K)")

def main():
    while True:
        print("\n1.Insert  2.Delete  3.Retrieve  4.Demo  5.Row  6.Col  7.Sparse  8.Complexity  9.Exit")
        ch = input("Choice: ")
        if ch == '1':
            INSERT()
        elif ch == '2':
            DELETE()
        elif ch == '3':
            RETRIEVE()
        elif ch == '4':
            POPULATE()
        elif ch == '5':
            ROW_MAJOR()
        elif ch == '6':
            COLUMN_MAJOR()
        elif ch == '7':
            SPARSE()
        elif ch == '8':
            COMPLEXITY()
        elif ch == '9':
            break
        else:
            print("Invalid!")

main()
