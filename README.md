# Forex-News-Tracker
[settings]
default = forex_news.settings
# Forex News Scraper Package
BOT_NAME = "forex_news"

SPIDER_MODULES = ["forex_news.spiders"]
NEWSPIDER_MODULE = "forex_news.spiders"

ROBOTSTXT_OBEY = False
USER_AGENT = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
# Spiders Module
import json
from datetime import datetime, timedelta, timezone
import scrapy


class ForexFactorySpider(scrapy.Spider):
    name = "ff_news"
    start_urls = ["https://nfs.faireconomy.media/ff_calendar_thisweek.json"]

    def parse(self, response):
        events = json.loads(response.text)
        bd_tz = timezone(timedelta(hours=6))

        for event in events:
            impact = event.get("impact", "")
            currency = event.get("country", "")

            if impact in ["High", "Medium"]:
                raw_date = event.get("date", "")
                bd_time = raw_date

                try:
                    dt = datetime.fromisoformat(raw_date.replace("Z", "+00:00"))
                    bd_time = dt.astimezone(bd_tz).strftime("%Y-%m-%d %I:%M %p BDT")
                except ValueError:
                    pass

                yield {
                    "time_bd": bd_time,
                    "currency": currency,
                    "impact": impact,
                    "title": event.get("title", ""),
                    "forecast": event.get("forecast", "N/A"),
                    "previous": event.get("previous", "N/A"),
                }
                
