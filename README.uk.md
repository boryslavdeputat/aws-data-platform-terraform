# AWS Data Platform Terraform

**Мови:** [English](README.md) · [Українська](README.uk.md)

> Практичний матеріал від [Boryslav Deputat](https://github.com/boryslavdeputat) - Cloud / SRE / Platform.
> Сайти: [Portfolio](https://boryslavdeputat.com/) · [ClawDBot / KLAV (UA AI)](https://clawdbot.llc/) · [Walk ATX Pet](https://walkatxpet.com/) · [DepuTater](https://deputater.com/)

Terraform-модулі для AWS data platform: Aurora PostgreSQL, MSK, ElastiCache Redis, OpenSearch.

## Оновлення 2027

Ті самі чотири сервіси тепер стоять під більшістю AI-навантажень: вектори в OpenSearch або Aurora pgvector, фічі стримляться через MSK у Redis, а інференс-ендпоінти потребують дисципліни тегів і витрат. Оновлення 2027 показує, як накласти наявні модулі на векторні сховища і патерн feature store, додає рекомендації щодо лендінг-зони для GPU і ML, а також визначає говернанс і контроль витрат для тренувальних даних та інференсу. Див. [docs/2027-update.md](docs/2027-update.md).

## Швидкий старт

```bash
cd examples/full-data-platform
cp terraform.tfvars.example terraform.tfvars
terraform init && terraform plan
```

## Відмова від відповідальності

Освітній і практичний матеріал. Перевіряйте під ваші compliance, cost і SLO перед production.

## Контакти

- Portfolio: https://boryslavdeputat.com/
- ClawDBot / KLAV (UA AI): https://clawdbot.llc/
- Email: info@boryslavdeputat.com

## Ліцензія

MIT - див. [LICENSE](LICENSE).
