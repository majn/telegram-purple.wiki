## BUGS (Ordered by estimated effort):


### Low:

- ~~HTML shows up escaped in secret chat~~ [#430](https://github.com/majn/telegram-purple/issues/430)
- Windows file/media links broken [#414](https://github.com/majn/telegram-purple/issues/414)
- Provide error message when user_info cannot be fetched [#401](https://github.com/majn/telegram-purple/issues/401)


### Intermediate:

- User status with ``fuzzy'' value not updated correctly [#379](https://github.com/majn/telegram-purple/issues/379)
- Deleting contacts re-appear after restart [#369](https://github.com/majn/telegram-purple/issues/369)


### High:

- Supergroups re-sending old channel messages (probably related: #378 #396 #358 #351)	
- No windows build for 1.3.1 yet https://github.com/majn/telegram-purple/pull/397

		
### Very High:

- Secret chats "hole in seq", i.e. guarantee correct secret message order and ``restore'' from swaps during transport


 
### Unknown cause / Requires research

- Line-breaks not preserved in pidgin history [#362](https://github.com/majn/telegram-purple/issues/362)
- "Foreign" users moved back to "Telegram" [#373](https://github.com/majn/telegram-purple/issues/373)
- Sessions still not refreshed (despite implemented) [#419](https://github.com/majn/telegram-purple/issues/419)
- Supergroups not syncing [#410](https://github.com/majn/telegram-purple/issues/410)
- Account disconnects
- Some chats do not exist / joining INVALID_PEER_ID
- Contact without name/username just phone number causes crash [#349](https://github.com/majn/telegram-purple/issues/349)
- Secret chats cannot receive messages

## FEATURES ordered by effort:
 
### Low:

- Support "PURPLE_MESSAGE_REMOTE_SEND" message flag for libpurple >= 2.12.0 [#382](https://github.com/majn/telegram-purple/issues/382)
 
### Intermediate:

- Support adding users by @username 
- Handle new invite link format https://github.com/majn/telegram-purple/issues/357
- Support global user search

		
### High:

- Support for sending "Stickers"
- Support for fetching past history on first login


 
 