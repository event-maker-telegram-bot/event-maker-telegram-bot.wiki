# MVP Specs

1. The bot welcomes a new user and provides instructions about commands.
1. The bot has `New event` command, which will consequently ask a user for:
    1. an event name
    1. the event date (providing a guide on how to format it) (asking until the correct input is received)
    1. is it a full-day event? If yes (`true`), the bot asks for:
        1. the event start time (providing a guide on how to format it) (asking until the correct input is received)
        1. the event end time (providing a guide on how to format it) (asking until the correct input is received)
    1. the event location (string value without validation is enough)
1. After all the answers are received, the bot generates and sends an event together with the specific calendar links.
1. We won't have a database to store events, the current event in creation process will be in a process memory, if the process is restarted, the unfinished event is gone.
1. The bot should react on any inappropriate message / file with suggestion to create a new event with the `New event` command.
1. Any time a user my initiate another event creation with the `New event` command.