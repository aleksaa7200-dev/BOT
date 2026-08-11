import os
import discord
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)


@bot.event
async def on_ready():
  print(f"Uspješno prijavljen kao {bot.user}! Tito je spreman.")


@bot.command(name="tito")
async def tito_komanda(ctx):
  await ctx.send("Revolucija je u tijeku, druže! Što treba?")


bot.run(os.getenv("DISCORD_TOKEN"))
