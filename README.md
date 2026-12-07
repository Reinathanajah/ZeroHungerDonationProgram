<div align="center">
  <img src="assets/zerohunger_logo.png" width="300" alt="ZeroHunger Donation Program Logo" />

  # ZeroHunger Donation Program

  My First Project in C
</div>

This is my very first project written in C, built back when I was first learning how pointers, structs, unions, enums, and dynamic memory allocation actually work together in a real program. It is a simple terminal-based food donation tracker inspired by SDG 2 (Zero Hunger) that lets donors register their profile, validate country and continent dialing codes, pick food aid categories (staples, snacks, supplements, animal products, or produce), and inspect hunger statistics across African countries.

Everything lives in a single file (`main.c`) using standard C libraries (`stdio.h`, `stdlib.h`, `string.h`, `ctype.h`) with `malloc` and `memcpy` to handle dynamic lists. Looking back, the code is far from perfect, and that is exactly why I keep it here as a milestone of where my programming journey in C started.

## Build and Run

```bash
git clone https://github.com/Reinathanajah/ZerohungerDonationProgram.git
cd ZerohungerDonationProgram
gcc main.c -o zerohunger
./zerohunger
```
