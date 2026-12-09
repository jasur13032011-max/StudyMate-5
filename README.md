# StudyMate-5
StudyMate loyihasida muddati 24 soat ichida bo'lgan, bajarilmagan topshiriqlar uchun Telegram orqali avtomatik eslatma yuboruvchi `send_reminders` Django management command quyida keltirilgan.

---

### 1. `Topshiriq` modelida muddat (`muddat`) maydoni

24 soatlik oynani tekshirish uchun `Topshiriq` modelida `DateTimeField` (`muddat` yoki `deadline`) bo'lishi kerak:

```python
from django.conf import settings
from django.db import models


class Topshiriq(models.Model):
    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="topshiriqlar",
    )
    sarlavha = models.CharField(max_length=200)
    bajarildi = models.BooleanField(default=False)
    muddat = models.DateTimeField(null=True, blank=True, db_index=True)
    yaratilgan_vaqt = models.DateTimeField(auto_now_add=True)

    def __str__(self) -> str:
        return f"{self.sarlavha} ({self.user.username})"

```

Migratsiyani yarating va qo'llang:

```bash
python manage.py makemigrations
python manage.py migrate

```

---

### 2. `send_reminders` management command

Fayl joylashuvi: `studymate/management/commands/send_reminders.py` (agar app nomi boshqacha bo'lsa, masalan `tasks`, `tasks/management/commands/send_reminders.py` ichiga qo'ying va `__init__.py` fayllari borligini tekshiring).

```python
import os
from datetime import timedelta

import requests
from django.conf import settings
from django.core.management.base import BaseCommand
from django.utils import timezone

from tasks.models import Topshiriq


class Command(BaseCommand):
    help = "Muddati 24 soat ichida bo'lgan bajarilmagan topshiriqlar uchun Telegram eslatma yuboradi."

    def handle(self, *args, **options):
        bot_token = (
            getattr(settings, "TELEGRAM_BOT_TOKEN", "")
            or os.environ.get("TELEGRAM_BOT_TOKEN", "")
        ).strip()

        if not bot_token:
            self.stderr.write(
                self.style.ERROR("TELEGRAM_BOT_TOKEN sozlanmagan (settings yoki env).")
            )
            return

        now = timezone.now()
        window_end = now + timedelta(hours=24)

        # Faqat bajarilmagan, muddati hozir va +24 soat oralig'ida bo'lgan,
        # hamda Telegram chat_id'si bog'langan foydalanuvchi topshiriqlari:
        topshiriqlar = (
            Topshiriq.objects.select_related("user", "user__profile")
            .filter(
                bajarildi=False,
                muddat__isnull=False,
                muddat__gte=now,
                muddat__lte=window_end,
            )
            .exclude(user__profile__isnull=True)
            .exclude(user__profile__telegram_chat_id__isnull=True)
            .order_by("muddat")
        )

        api_url = f"https://api.telegram.org/bot{bot_token}/sendMessage"
        sent_count = 0

        for task in topshiriqlar:
            chat_id = task.user.profile.telegram_chat_id
            local_deadline = timezone.localtime(task.muddat).strftime("%Y-%m-%d %H:%M")

            text = (
                "⏰ *StudyMate Eslatma*\n\n"
                f"📌 *Topshiriq:* {task.sarlavha}\n"
                f"🗓 *Muddati:* {local_deadline} (24 soat ichida)\n"
                "Holati: Bajarilmagan"
            )

            try:
                resp = requests.post(
                    api_url,
                    json={
                        "chat_id": chat_id,
                        "text": text,
                        "parse_mode": "Markdown",
                    },
                    timeout=10,
                )
                resp.raise_for_status()
                data = resp.json()
                if data.get("ok"):
                    sent_count += 1
                    self.stdout.write(
                        self.style.SUCCESS(
                            f"Yuborildi: '{task.sarlavha}' -> {task.user.username} ({chat_id})"
                        )
                    )
                else:
                    self.stderr.write(
                        self.style.WARNING(
                            f"Telegram API xatosi (task_id={task.id}): {data}"
                        )
                    )
            except requests.RequestException as exc:
                self.stderr.write(
                    self.style.ERROR(
                        f"So'rov yuborishda xatolik (task_id={task.id}): {exc}"
                    )
                )

        self.stdout.write(f"Jami yuborilgan eslatmalar: {sent_count}")

```

---

### 3. Qo'lda ishga tushirish va `cron` sozlash

#### Qo'lda sinash

```bash
export TELEGRAM_BOT_TOKEN="bot_tokeningiz"
python manage.py send_reminders

```

Kutilgan natija (namuna):

```text
Yuborildi: 'Django auth topshirig'i' -> talaba1 (123456789)
Jami yuborilgan eslatmalar: 1

```

#### `cron` orqali har soatda ishga tushirish

Terminalda `crontab -e` buyrug'ini ochib, loyiha yo'li va virtual muhitga mos qator qo'shing (masalan, har soatning 0-daqiqasida):

```cron
0 * * * * cd /path/to/studymate/backend && /path/to/studymate/.venv/bin/python manage.py send_reminders >> /var/log/studymate_reminders.log 2>&1

```

`cron` jadvalini tekshirish va logni ko'rish:

```bash
crontab -l
tail -n 20 /var/log/studymate_reminders.log

```
