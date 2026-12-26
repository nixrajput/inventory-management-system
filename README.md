# Inventory Management System
An Inventory Management System software for desktop to manage inventory.

## Screenshots

![Screenshot 1](https://github.com/nixrajput/inventory-management-system/blob/master/Screenshot%20(1).png)

![Screenshot 2](https://github.com/nixrajput/inventory-management-system/blob/master/Screenshot%20(2).png)

![Screenshot 3](https://github.com/nixrajput/inventory-management-system/blob/master/Screenshot%20(3).png)

## App Features

- Manage brand collections and status.
- Manage category collections and status.
- Manage product collections and status.
- Manage orders received or delivered.
- Print Invoices and Reports.

## Run

You need Python 3.10 with Tkinter, an Oracle database, and the Oracle Client libraries that `cx_Oracle` uses.

Python 3.10 is the newest version with a prebuilt `cx_Oracle`, for Windows and Linux. It has had no security fixes since October 2026, so use it only for this app. macOS has no prebuilt package.

1. Create the tables, sequences and triggers in your database. The SQL is in [db_structures](db_structures), between notes and Python code. Then insert your own row into the table `admin`, because the app has no form for the first login. It stores the password as plain text, so use one that you use nowhere else.
2. Write your own user, password and address into `cx_Oracle.connect(...)` in the function `Database` of `main.py`.
3. Install the packages and start the app in the project folder, because it opens its images by relative path:

   ```bash
   pip install -r requirements.txt
   python main.py
   ```

The packages were installed and imported in December 2026. The app itself was not tested then, because that needs an Oracle database.

## Contributing

Contributions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) lists the checks that a PR has to pass. Bugs and ideas go to [Issues](https://github.com/nixrajput/inventory-management-system/issues). Vulnerabilities follow the [security policy](https://github.com/nixrajput/.github/blob/main/SECURITY.md).

## License

Licensed under the MIT license. See [LICENSE](LICENSE).

## Connect With Me

[GitHub][github] | [Facebook][facebook] | [Twitter][twitter] | [LinkedIn][linkedin] | [Instagram][instagram]

[github]: https://github.com/nixrajput
[facebook]: https://facebook.com/nixrajput07
[twitter]: https://twitter.com/nixrajput07
[instagram]: https://instagram.com/nixrajput
[linkedin]: https://linkedin.com/in/nixrajput
