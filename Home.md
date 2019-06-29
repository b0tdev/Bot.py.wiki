Welcome to the Bot.py wiki!

![Bot.py (prodigy)](https://imgur.com/ea2WcBp)

# Bot Details

**This Bot is Made Using Python. It can do. Moderation, Shows the Latency(ping), Chat Bot**


***

### Examples For Python Code

_To Install Modules_
`pip install discord.py`
_Voice Module_
`pip install discord.py[voice`

**Reply Code**
`import discord

class MyClient(discord.Client):
    async def on_ready(self):
        print(self.user.name)
        print(self.user.id)
        ptint('Success')
        

    async def on_message(self, message):
        # we do not want the bot to reply to itself
        if message.author.id == self.user.id:
            return

        if message.content.startswith('!hello'):
            await message.channel.send('Hello {0.author.mention}'.format(message))
                     
client = MyClient()
client.run('TOKEN')`

_Replace 'TOKEN' With Your Bot Token_

**Creator and Publisher**
@TW彡《PRØDIGY》
#2797


