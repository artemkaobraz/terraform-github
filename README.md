# Практика № 13. Terraform и GitHub

Terraform создаёт учебный репозиторий, защищает ветку `main`, даёт доступ проверяющему и настраивает webhook.

Скопируйте пример и заполните `terraform.tfvars`:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Создайте токен GitHub (classic) с правом `public_repo` и введите его в Bash:

```bash
read -rs -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
terraform init
terraform plan -out=lab.tfplan
```

Проверьте план и примените его:

```bash
terraform apply lab.tfplan
```

Для нового репозитория имя должно быть свободно. Для существующих ресурсов нужен исходный state или импорт.
