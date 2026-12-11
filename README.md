# Loan Calculator

A Python command-line learning project for exploring fixed and declining monthly payments. It uses `argparse` and the Python standard library.

## Run

```sh
python "loan calculation" --help
python "loan calculation" --type=annuity --principal=1000 --periods=12 --interest=10
python "loan calculation" --type=diff --principal=1000 --periods=3 --interest=10
```

Use `--interest` for an annual percentage rate and `--periods` for months. In annuity mode, supply two of principal, payment and periods; the program calculates the missing value. In differential mode, supply principal and periods and omit payment.

This is an educational exercise, not an estimate of terms from a lender.
