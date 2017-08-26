
Permissify can optionally handle chat for you. By default, this is disabled

## Enabling chat formatting

To enable chat formatting, use the command `/permissify format enable`.

## Disabling chat formatting

To disable chat formatting, use the command `/permissify format disable`.

## Setting custom formatters

Formatters are completely customizable, and have formatted variables.

The default formatter for chat messages is: `{group} {username}: {message}`

The default formatter for whispers is: `{senderGroup} {username} > {receiverGroup} {to}: {message}`

Those are using all of the available variables.

To set a custom formatter, use the command `/permissify format [chat|whisper] [format]`.