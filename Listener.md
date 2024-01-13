# Description
The package you are referring to contains default implementations of listeners that can be used to connect JDA events to the EventHandler.

## DefaultInteractionReceiver
The DefaultInteractionReceiver class is a listener that listens for various types of interaction events in a Discord chat server.

```java
public class DefaultInteractionReceiver extends ListenerAdapter {

    private final EventHandler handler;

    public DefaultInteractionReceiver(EventHandler handler) {
        this.handler = handler;
    }

    @Override
    public void onModalInteraction(@NotNull ModalInteractionEvent event) {
        handler.onModalEvent(event.getModalId(), event);
    }

    @Override
    public void onButtonInteraction(@NotNull ButtonInteractionEvent event) {
        handler.onButtonEvent(event.getId(), event);
    }

    @Override
    public void onStringSelectInteraction(StringSelectInteractionEvent event) {
        handler.onStringSelectionMenuEvent(event.getId(), event);
    }

}
```

## DefaultMessageReceiver
The DefaultMessageReceiver class is a listener that listens for MessageReceivedEvent in a Discord chat server.

```java
public class DefaultMessageReceiver extends ListenerAdapter {

    private final EventHandler handler;

    private boolean autoDelete = false;

    public DefaultMessageReceiver(final EventHandler handler, final boolean autoDelete) {
        this.handler = handler;
        this.autoDelete = autoDelete;
    }

    @Override
    public void onMessageReceived(@NotNull MessageReceivedEvent event) {
        String[] args = event.getMessage().getContentRaw().split(" ");
        if (event.isFromGuild()) {
            if (autoDelete) {
                event.getMessage().delete().queue();
            }
            handler.onPublicChannelEvent(args[0], event);
            return;
        }

        handler.onPrivateChannelEvent(args[0], event);
    }
}
```

# DefaultReactionReceiver
The DefaultReactionReceiver class is a listener that listens for MessageReactionAddEvent in a Discord chat server.

```java
public class DefaultReactionReceiver extends ListenerAdapter {

    private final EventHandler handler;

    private final MultiKeyMap<String,String> map = new MultiKeyMap<>();

    public DefaultReactionReceiver(final EventHandler handler) {
        this.handler = handler;
    }

    public MultiKeyMap<String, String> getMap() {
        return map;
    }

    @Override
    public void onMessageReactionAdd(@NotNull MessageReactionAddEvent event) {
        Optional<String> identifier = Optional.ofNullable(map.get(event.getChannel().getId() + "/" + event.getMessageId()));

        if (!identifier.isPresent()) {
            return;
        }

        if (event.isFromGuild()) {
            handler.onPublicReactionEvent(identifier.get(), event);
            return;
        }

        handler.onPrivateReactionEvent(identifier.get(), event);
    }
}
```

# DefaultSlashReceiver
The DefaultSlashReceiver class is a listener that listens for various types of SlashCommandInteractionEvent in a Discord chat server.

```java
public class DefaultSlashReceiver extends ListenerAdapter {

    private final EventHandler handler;

    public DefaultSlashReceiver(EventHandler handler) {
        this.handler = handler;
    }

    @Override
    public void onSlashCommandInteraction(@NotNull SlashCommandInteractionEvent event) {
        if (event.isFromGuild()) {
            handler.onGuildSlashEvent(event.getName(),event);
            return;
        }

        handler.onGlobalSlashEvent(event.getName(), event);
    }

    @Override
    public void onUserContextInteraction(@NotNull UserContextInteractionEvent event) {
        if (event.isFromGuild()) {
            handler.onGuildUserContextEvent(event.getName(), event);
            return;
        }

        handler.onGlobalUserContextEvent(event.getName(), event);
    }

    @Override
    public void onMessageContextInteraction(@NotNull MessageContextInteractionEvent event) {
        if (event.isFromGuild()) {
            handler.onGuildMessageContextEvent(event.getName(), event);
            return;
        }

        handler.onGlobalMessageContextEvent(event.getName(), event);
    }

    @Override
    public void onEntitySelectInteraction(EntitySelectInteractionEvent event) {
        handler.onEntitySelectionMenuEvent(event.getId(), event);
    }

    @Override
    public void onStringSelectInteraction(@NotNull StringSelectInteractionEvent event) {
        handler.onStringSelectionMenuEvent(event.getId(), event);
    }
}
```

# Others

- DefaultServerNotifier (Notify about optional Events)