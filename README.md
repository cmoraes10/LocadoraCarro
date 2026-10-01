# LocadoraCarro

A Java car rental invoice calculator. The billing rule follows the rental duration: rentals up to 12 hours are charged per hour rounded up, and rentals over 12 hours are charged per day rounded up. Brazilian tax rates are applied on top: 20% for invoices up to R$100 and 15% above that.

## Structure

```
src/
  application/Program.java       entry point, reads input and prints the invoice
  model/entities/CarRental.java  holds the rental period and the generated invoice
  model/entities/Vehicle.java    the rented vehicle identified by model name
  model/entities/Invoice.java    basic payment, tax, and total
  model/services/TaxService.java tax calculation interface
  model/services/BrazilTaxService.java  Brazilian tax implementation
  model/services/RentalService.java     billing logic
```

## Run

Compile from the `src` directory and run `application.Program`:

```sh
javac -d out $(find src -name "*.java")
java -cp out application.Program
```

## License

MIT.
