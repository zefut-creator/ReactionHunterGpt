from typing import Any, Dict, List
import random

from base_plugin import BasePlugin, HookResult, MenuItemData, MenuItemType
from ui.settings import Header, Input, Switch, Text

__id__ = "reaction_hunter"
__name__ = "Reaction Hunter"
__description__ = "React to selected users' trigger messages in selected chats."
__author__ = "@sayhek"
__version__ = "1.0.0"
__icon__ = "exteraPlugins/1"
__app_version__ = ">=12.5.1"
__sdk_version__ = ">=1.4.4.3"
__category__ = ["chats", "tools"]


class ReactionHunter(BasePlugin):
    def on_plugin_load(self):
        # Updates are inspected without modifying Telegram messages.
        self.add_hook("TL_updateNewMessage")
        self.add_hook("TL_updateNewChannelMessage")
        self.add_menu_item(
            MenuItemData(
                menu_type=MenuItemType.CHAT_ACTION_MENU,
                text="Reaction Hunter: toggle in this chat",
                on_click=self.toggle_chat,
                icon="msg_reactions",
                priority=20,
            )
        )
        self.logger.info("Reaction Hunter loaded")

    def create_settings(self) -> List[Any]:
        return [
            Header(text="Reaction Hunter"),
            Switch(key="enabled", text="Enable plugin", default=True),
            Input(
                key="target_user_id",
                text="Target user ID",
                default="",
                subtext="Numeric Telegram user ID",
            ),
            Input(
                key="trigger",
                text="Trigger phrase",
                default="среди реакций",
            ),
            Input(
                key="reactions",
                text="Emoji list",
                default="🔥, ❤️, 👍",
                subtext="Comma-separated; one is chosen randomly",
            ),
            Text(
                text="Per-chat control",
                subtext="Open a chat, tap its three-dot menu, then Reaction Hunter.",
                icon="msg_info",
            ),
        ]

    def _enabled_chats(self):
        chats = self.get_setting("enabled_chats", [])
        return chats if isinstance(chats, list) else []

    def toggle_chat(self, context: Dict[str, Any]):
        dialog_id = context.get("dialog_id")
        if dialog_id is None:
            dialog_id = context.get("dialogId")
        if dialog_id is None:
            self.logger.warning("Chat menu context has no dialog_id: %s", list(context.keys()))
            return

        dialog_id = int(dialog_id)
        chats = self._enabled_chats()
        if dialog_id in chats:
            chats.remove(dialog_id)
            state = "OFF"
        else:
            chats.append(dialog_id)
            state = "ON"
        self.set_setting("enabled_chats", chats)
        self.logger.info("Reaction Hunter %s for dialog %s", state, dialog_id)

    def _attr(self, obj, name, default=None):
        try:
            return getattr(obj, name)
        except Exception:
            return default

    def _sender_id(self, message):
        # Telegram Message.from_id is a Peer object.
        peer = self._attr(message, "from_id")
        uid = self._attr(peer, "user_id")
        if uid:
            return int(uid)
        return None

    def _dialog_id(self, message, update):
        # For ordinary messages, use the peer stored on the message.
        direct = self._attr(message, "dialog_id")
        if direct:
            return int(direct)

        peer = self._attr(message, "peer_id")
        if peer is None:
            peer = self._attr(message, "to_id")
        if peer is None:
            return None

        uid = self._attr(peer, "user_id")
        cid = self._attr(peer, "chat_id")
        chid = self._attr(peer, "channel_id")
        if uid:
            return int(uid)
        if cid:
            return -int(cid)
        if chid:
            return -int(chid)
        return None

    def _message_text(self, message):
        value = self._attr(message, "message", "")
        return str(value or "")

    def on_update_hook(self, update_name: str, account: int, update: Any) -> HookResult:
        try:
            if update_name not in ("TL_updateNewMessage", "TL_updateNewChannelMessage"):
                return HookResult()
            if not self.get_setting("enabled", True):
                return HookResult()

            message = self._attr(update, "message")
            if message is None:
                return HookResult()

            wanted = str(self.get_setting("target_user_id", "")).strip()
            if not wanted or not wanted.isdigit():
                return HookResult()
            if self._sender_id(message) != int(wanted):
                return HookResult()

            dialog_id = self._dialog_id(message, update)
            if dialog_id is None or dialog_id not in self._enabled_chats():
                return HookResult()

            trigger = str(self.get_setting("trigger", "среди реакций")).strip()
            body = self._message_text(message)
            if not trigger or trigger.casefold() not in body.casefold():
                return HookResult()

            message_id = int(self._attr(message, "id", 0) or 0)
            if not message_id:
                return HookResult()

            # Prevent duplicate reactions if Telegram delivers the same update twice.
            key = "%s:%s" % (dialog_id, message_id)
            processed = self.get_setting("processed_messages", [])
            if not isinstance(processed, list):
                processed = []
            if key in processed:
                return HookResult()
            processed.append(key)
            self.set_setting("processed_messages", processed[-300:])

            choices = [
                item.strip()
                for item in str(self.get_setting("reactions", "🔥, ❤️, 👍")).split(",")
                if item.strip()
            ]
            if not choices:
                return HookResult()

            emoji = random.choice(choices)
            self._send_reaction(account, dialog_id, message_id, emoji)
        except Exception:
            self.logger.exception("Failed to process incoming message")
        return HookResult()

    def _send_reaction(self, account: int, dialog_id: int, message_id: int, emoji: str):
        # Resolve the peer and send through the active Telegram client API.
        # This path is intentionally isolated: API names differ between app builds.
        try:
            from org.telegram.tgnet import TLRPC
            from client_utils import send_request, get_messages_controller

            controller = get_messages_controller(account)
            peer = controller.getInputPeer(dialog_id)

            request = TLRPC.TL_messages_sendReaction()
            request.peer = peer
            request.msg_id = message_id
            reaction = TLRPC.TL_reactionEmoji()
            reaction.emoticon = emoji
            request.reaction.add(reaction)
            request.big = False
            request.add_to_recent = True

            def callback(response, error):
                if error:
                    self.logger.warning("Reaction send failed: %s", getattr(error, "text", error))
                else:
                    self.logger.info("Reacted %s to message %s", emoji, message_id)

            send_request(request, callback, account=account)
        except Exception:
            self.logger.exception(
                "Could not send reaction. Verify send_request and peer resolution for this app build."
            )
