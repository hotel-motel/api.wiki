**1.** Create `.env` file(copy data of [`.env.example`](https://github.com/hotel-motel/api/blob/main/.env.example) to it )

**2.** Setup configs in `.env` file([Database](https://github.com/hotel-motel/api/blob/main/.env.example#L10), [Queue](https://github.com/hotel-motel/api/blob/main/.env.example#L20), [Cache](https://github.com/hotel-motel/api/blob/main/.env.example#L18), [Mail](https://github.com/hotel-motel/api/blob/main/.env.example#L31), [Zarinpal](https://github.com/hotel-motel/api/blob/main/.env.example#L54), [JWT](https://github.com/hotel-motel/api/blob/main/.env.example#L58), [Redis](https://github.com/hotel-motel/api/blob/main/.env.example#L26), and etc configs)

**3.** Migrate database with below command:

```shell script
  php artisan migrate
```