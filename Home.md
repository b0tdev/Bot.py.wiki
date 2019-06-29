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
.. code:: py

    import discord

    class MyClient(discord.Client):
        async def on_ready(self):
            print('Logged on as', self.user)

        async def on_message(self, message):
            # don't respond to ourselves
            if message.author == self.user:
                return

            if message.content == 'ping':
                await message.channel.send('pong')

    client = MyClient()
    client.run('token')

**Creator and Publisher**
@TW彡《PRØDIGY》
#2797


