import random
import re
import time
from collections import OrderedDict
from typing import Any, List, Optional, Set

from base_plugin import BasePlugin, HookResult, MenuItemData, MenuItemType
from client_utils import (
    get_media_data_controller,
    get_messages_controller,
    get_user_config,
    send_request,
)
from org.telegram.tgnet import TLRPC
from ui.bulletin import BulletinHelper
from ui.settings import Divider, Header, Input, Switch, Text

__id__ = "reaction_hunter"
__name__ = "Reaction Hunter"
__description__ = "Ставит случайную реакцию на сообщения выбранного пользователя, если в них есть фраза-триггер."
__author__ = "you"
__version__ = "1.0.0"
__icon__ = "exteraPlugins/1"
__app_version__ = ">=12.5.1"
__sdk_version__ = ">=1.4.5.0"

DEFAULT_TRIGGER = "среди реакций"
DEFAULT_REACTIONS = "🔥,❤️,💀,⚡,👍"
MAX_MESSAGE_AGE_SEC = 300      # старые сообщения (после долгого офлайна) игнорируем
DEDUPE_LIMIT = 3000

# Быстрый выбор в настройках (стандартные реакции Telegram)
PRESET_REACTIONS = [
    "👍", "👎", "❤️", "🔥", "🥰", "👏", "😁", "🤔", "🤯", "😱", "🎉", "🤩",
    "🙏", "👌", "🤡", "💯", "🤣", "⚡", "🏆", "💔", "😍", "🐳", "👀", "🗿", "😎", "🤝",
]


# ---------------------------------------------------------------- helpers

def _strip_vs(s: str) -> str:
    return s.replace("\ufe0f", "")


def _norm_text(s: str) -> str:
    return " ".join((s or "").lower().replace("ё", "е").split())


def _peer_id(peer) -> int:
    """TLRPC.Peer -> dialog-style id (user > 0, chat/channel < 0)."""
    if peer is None:
        return 0
    for field, sign in (("channel_id", -1), ("chat_id", -1), ("user_id", 1)):
        v = getattr(peer, field, 0)
        if v:
            return sign * int(v)
    return 0


def _sender_id(msg) -> int:
    sid = _peer_id(getattr(msg, "from_id", None))
    if sid:
        return sid
    pid = _peer_id(getattr(msg, "peer_id", None))
    return pid if pid > 0 else 0  # в личке отправитель = собеседник


def _split_list(raw: str) -> List[str]:
    return [p for p in re.split(r"[,;\s]+", raw or "") if p]


def _parse_ids(raw: str) -> Set[int]:
    return {int(p) for p in _split_list(raw) if re.fullmatch(r"-?\d+", p)}


def _emoji_key(emoji: str) -> str:
    return "pick_" + "_".join("%x" % ord(c) for c in _strip_vs(emoji))


class ReactionHunterPlugin(BasePlugin):
    def on_plugin_load(self):
        self._seen = OrderedDict()
        self.add_hook("TL_updateNewMessage")
        self.add_hook("TL_updateNewChannelMessage")

        self.add_menu_item(MenuItemData(
            menu_type=MenuItemType.CHAT_ACTION_MENU,
            text="⚡ Reaction Hunter",
            on_click=self._on_chat_menu_click,
            item_id="reaction_hunter_chat_toggle",
            icon="msg_reactions",
            priority=10,
        ))
        self.add_menu_item(MenuItemData(
            menu_type=MenuItemType.PROFILE_ACTION_MENU,
            text="⚡ Reaction Hunter: цель вкл/выкл",
            on_click=self._on_profile_click,
            item_id="reaction_hunter_profile_target",
            icon="msg_reactions",
        ))
        self.add_menu_item(MenuItemData(
            menu_type=MenuItemType.MESSAGE_CONTEXT_MENU,
            text="⚡ Reaction Hunter: автор — цель",
            on_click=self._on_message_menu_click,
            item_id="reaction_hunter_message_target",
            icon="msg_reactions",
        ))
        self.logger.info("Reaction Hunter loaded")

    # ------------------------------------------------------------ settings

    def create_settings(self) -> List[Any]:
        return [
            Header(text="Основное"),
            Switch(key="enabled", text="Reaction Hunter", default=True,
                   subtext="Главный переключатель ON/OFF", icon="msg_reactions"),
            Header(text="Цель"),
            Input(key="user_ids", text="ID пользователя", default="",
                  subtext="Число (можно несколько через запятую) или @username (если он уже известен клиенту)",
                  icon="msg_contacts", on_change=self._on_user_ids_change),
            Text(text="Как выбрать пользователя из Telegram",
                 subtext="Профиль → меню ⋮ → «⚡ Reaction Hunter: цель вкл/выкл», либо долгое нажатие на его сообщение",
                 icon="msg_info"),
            Header(text="Триггер и реакции"),
            Input(key="trigger", text="Фраза-триггер", default=DEFAULT_TRIGGER,
                  subtext="Без учёта регистра, ищется внутри текста", icon="msg_text"),
            Input(key="reactions", text="Список реакций", default=DEFAULT_REACTIONS,
                  subtext="Эмодзи через запятую — добавляйте и удаляйте прямо здесь", icon="msg_reactions"),
            Text(text="Быстрый выбор реакций", icon="msg_add",
                 create_sub_fragment=self._create_picker_page),
            Header(text="Чаты"),
            Input(key="chats", text="Включённые чаты", default="",
                  subtext="Формат «аккаунт:id», через запятую. Удобнее — пункт «⚡ Reaction Hunter» в меню чата",
                  icon="msg_chats"),
            Text(text="Показать список чатов", icon="msg_list",
                 create_sub_fragment=self._create_chats_page),
            Divider(text="Реакция ставится от аккаунта, на который пришло сообщение."),
        ]

    def _create_picker_page(self) -> List[Any]:
        current = {_strip_vs(e) for e in _split_list(self.get_setting("reactions", DEFAULT_REACTIONS))}
        items: List[Any] = [Header(text="Нажмите, чтобы добавить/убрать")]
        for emoji in PRESET_REACTIONS:
            key = _emoji_key(emoji)
            # синхронизируем сохранённое состояние переключателя со списком
            self.set_setting(key, _strip_vs(emoji) in current)
            items.append(Switch(key=key, text=emoji, default=False,
                                on_change=self._make_pick_cb(emoji)))
        items.append(Divider(text="Изменения попадают в поле «Список реакций» (переоткройте экран, чтобы увидеть)."))
        return items

    def _make_pick_cb(self, emoji: str):
        def cb(new_value: bool):
            lst = _split_list(self.get_setting("reactions", DEFAULT_REACTIONS))
            lst = [e for e in lst if _strip_vs(e) != _strip_vs(emoji)]
            if new_value:
                lst.append(emoji)
            self.set_setting("reactions", ",".join(lst))
        return cb

    def _create_chats_page(self) -> List[Any]:
        items: List[Any] = [Header(text="Чаты, где включён Reaction Hunter")]
        entries = sorted(self._chat_entries())
        if not entries:
            items.append(Text(text="Пусто. Включите в меню нужного чата пункт «⚡ Reaction Hunter»."))
        for e in entries:
            acc, dlg = self._split_entry(e)
            title = self._dialog_title(acc if acc is not None else 0, dlg)
            items.append(Text(text=title, subtext=e, icon="msg_chats"))
        return items

    def _on_user_ids_change(self, new_value: str):
        """Если введён @username — пробуем превратить его в числовой ID."""
        try:
            parts = _split_list(new_value)
            if not parts or all(re.fullmatch(r"-?\d+", p) for p in parts):
                return
            resolved = []
            for p in parts:
                if re.fullmatch(r"-?\d+", p):
                    resolved.append(p)
                    continue
                uid = self._resolve_username(p.lstrip("@"))
                if uid:
                    resolved.append(str(uid))
                else:
                    BulletinHelper.show_info("Не удалось найти @%s. Введите числовой ID." % p.lstrip("@"))
            self.set_setting("user_ids", ",".join(resolved), reload_settings=True)
        except Exception:
            self.logger.exception("username resolve failed")

    def _resolve_username(self, username: str) -> int:
        from client_utils import get_selected_account
        obj = get_messages_controller(get_selected_account()).getUserOrChat(username)
        if obj is not None and isinstance(obj, TLRPC.User):
            return int(obj.id)
        return 0

    # ------------------------------------------------------------ storage

    def _chat_entries(self) -> Set[str]:
        return set(_split_list(self.get_setting("chats", "")))

    @staticmethod
    def _split_entry(entry: str):
        if ":" in entry:
            a, d = entry.split(":", 1)
            try:
                return int(a), int(d)
            except ValueError:
                return None, 0
        try:
            return None, int(entry)  # без аккаунта = любой
        except ValueError:
            return None, 0

    def _chat_enabled(self, account: int, dialog: int) -> bool:
        entries = self._chat_entries()
        return ("%d:%d" % (account, dialog)) in entries or str(dialog) in entries

    def _toggle_chat(self, account: int, dialog: int) -> bool:
        entries = self._chat_entries()
        full, bare = "%d:%d" % (account, dialog), str(dialog)
        if full in entries or bare in entries:
            entries.discard(full)
            entries.discard(bare)
            state = False
        else:
            entries.add(full)
            state = True
        self.set_setting("chats", ",".join(sorted(entries)))
        return state

    def _dialog_title(self, account: int, dialog: int) -> str:
        try:
            mc = get_messages_controller(account)
            if dialog > 0:
                u = mc.getUser(dialog)
                if u is not None:
                    return ("%s %s" % (u.first_name or "", u.last_name or "")).strip() or str(dialog)
            else:
                c = mc.getChat(-dialog)
                if c is not None and c.title:
                    return str(c.title)
        except Exception:
            pass
        return str(dialog)

    # ------------------------------------------------------------ menus

    def _on_chat_menu_click(self, context):
        try:
            dialog = context.get("dialog_id")
            if not dialog:
                if context.get("userId"):
                    dialog = int(context["userId"])
                elif context.get("chatId"):
                    dialog = -abs(int(context["chatId"]))
            if not dialog:
                BulletinHelper.show_info("Не удалось определить чат")
                return
            account = int(context.get("account") or 0)
            state = self._toggle_chat(account, int(dialog))
            BulletinHelper.show_info("Reaction Hunter в этом чате: %s" % ("ВКЛ" if state else "ВЫКЛ"))
        except Exception:
            self.logger.exception("chat menu click failed")

    def _toggle_target(self, uid: int):
        ids = _parse_ids(self.get_setting("user_ids", ""))
        if uid in ids:
            ids.discard(uid)
            BulletinHelper.show_info("Reaction Hunter: пользователь %d убран из целей" % uid)
        else:
            ids.add(uid)
            BulletinHelper.show_info("Reaction Hunter: пользователь %d добавлен в цели" % uid)
        self.set_setting("user_ids", ",".join(str(i) for i in sorted(ids)))

    def _on_profile_click(self, context):
        try:
            uid = context.get("userId")
            if not uid and context.get("user") is not None:
                uid = context["user"].id
            if uid:
                self._toggle_target(int(uid))
            else:
                BulletinHelper.show_info("Откройте профиль пользователя (не группы)")
        except Exception:
            self.logger.exception("profile click failed")

    def _on_message_menu_click(self, context):
        try:
            message = context.get("message")
            uid = _sender_id(message.messageOwner) if message is not None else 0
            if uid > 0:
                self._toggle_target(uid)
            else:
                BulletinHelper.show_info("Не удалось определить автора сообщения")
        except Exception:
            self.logger.exception("message menu click failed")

    # ------------------------------------------------------------ core

    def on_update_hook(self, update_name: str, account: int, update: Any) -> HookResult:
        if update_name in ("TL_updateNewMessage", "TL_updateNewChannelMessage"):
            try:
                self._handle(account, update)
            except Exception:
                self.logger.exception("Reaction Hunter: handler error")
        return HookResult()

    def _handle(self, account: int, update: Any):
        if not self.get_setting("enabled", True):
            return
        msg = getattr(update, "message", None)
        if msg is None or msg.out:
            return
        text = msg.message
        if not text:
            return

        targets = _parse_ids(self.get_setting("user_ids", ""))
        if not targets:
            return
        sender = _sender_id(msg)
        if sender == 0 or sender not in targets:
            return

        dialog = _peer_id(getattr(msg, "peer_id", None))
        if dialog == 0 or not self._chat_enabled(account, dialog):
            return

        trigger = _norm_text(self.get_setting("trigger", DEFAULT_TRIGGER))
        if not trigger or trigger not in _norm_text(text):
            return

        if msg.date and time.time() - int(msg.date) > MAX_MESSAGE_AGE_SEC:
            return

        # свои сообщения не трогаем (на случай, если out не выставлен)
        try:
            me = int(get_user_config(account).getClientUserId())
        except Exception:
            me = 0
        if me and sender == int(me):
            return

        msg_id = int(msg.id)
        key = (account, dialog, msg_id)
        if key in self._seen:
            return
        self._seen[key] = True
        while len(self._seen) > DEDUPE_LIMIT:
            self._seen.popitem(last=False)

        emoji = self._pick_reaction(account, dialog)
        if not emoji:
            self.logger.warning("No usable reaction for dialog %d" % dialog)
            return
        self._send_reaction(account, dialog, msg_id, emoji)

    def _available_reactions(self, account: int) -> List[str]:
        try:
            m = get_media_data_controller(account).getReactionsMap()
            if m is not None:
                return [str(k) for k in m.keySet().toArray()]
        except Exception:
            self.logger.exception("getReactionsMap failed")
        return []

    def _chat_allowed(self, account: int, dialog: int) -> Optional[List[str]]:
        """None — неизвестно/всё разрешено; список — только эти; [] — реакции выключены."""
        if dialog > 0:
            return None
        try:
            cf = get_messages_controller(account).getChatFull(-dialog)
            if cf is None:
                return None
            ar = getattr(cf, "available_reactions", None)
            if ar is None:
                return None
            name = str(ar.getClass().getSimpleName())
            if name == "TL_chatReactionsNone":
                return []
            if name == "TL_chatReactionsSome":
                return [str(r.emoticon) for r in ar.reactions
                        if str(r.getClass().getSimpleName()) == "TL_reactionEmoji"]
        except Exception:
            self.logger.exception("chat reactions check failed")
        return None

    def _pick_reaction(self, account: int, dialog: int) -> Optional[str]:
        wanted = _split_list(self.get_setting("reactions", DEFAULT_REACTIONS))
        if not wanted:
            return None
        avail = self._available_reactions(account)
        chat_allowed = self._chat_allowed(account, dialog)
        if chat_allowed is not None and not chat_allowed:
            return None

        candidates: List[str] = []
        for e in wanted:
            cand = e
            if avail:
                cand = None
                if e in avail:
                    cand = e
                else:
                    for a in avail:
                        if _strip_vs(a) == _strip_vs(e):
                            cand = a
                            break
            if cand is None:
                continue
            if chat_allowed is not None and not any(_strip_vs(cand) == _strip_vs(a) for a in chat_allowed):
                continue
            candidates.append(cand)
        return random.choice(candidates) if candidates else None

    def _send_reaction(self, account: int, dialog: int, msg_id: int, emoji: str):
        peer = get_messages_controller(account).getInputPeer(dialog)
        if peer is None or isinstance(peer, TLRPC.TL_inputPeerEmpty):
            self.logger.warning("Input peer unavailable for %d" % dialog)
            return

        req = TLRPC.TL_messages_sendReaction()
        req.peer = peer
        req.msg_id = msg_id
        req.flags = req.flags | 1          # поле reaction присутствует
        r = TLRPC.TL_reactionEmoji()
        r.emoticon = emoji
        req.reaction.add(r)

        def on_done(response, error):
            if error is not None:
                self.logger.warning("sendReaction failed: %s" % getattr(error, "text", error))
                return
            try:
                if response is not None:
                    get_messages_controller(account).processUpdates(response, False)
            except Exception:
                self.logger.exception("processUpdates failed")

        send_request(req, on_done, account=account)