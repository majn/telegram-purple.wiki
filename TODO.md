## BUGS (Ordered by estimated effort):
	
### Low:

- ~~HTML shows up escaped in secret chat~~ [#430](https://github.com/majn/telegram-purple/issues/430)
- Windows file/media links broken [#414](https://github.com/majn/telegram-purple/issues/414)
- Provide error message when user_info cannot be fetched [#401](https://github.com/majn/telegram-purple/issues/401)
	

### Intermediate:

- Supergroups not syncing [#410](https://github.com/majn/telegram-purple/issues/410)
- Sessions still not refreshed (despite implemented) [#419](https://github.com/majn/telegram-purple/issues/419)
- User status not updated correctly [#379](https://github.com/majn/telegram-purple/issues/379)
- "Foreign" users moved back to "Telegram" [#373](https://github.com/majn/telegram-purple/issues/373)
- Line-breaks not preserved in pidgin history [#362](https://github.com/majn/telegram-purple/issues/362)
- Deleting contacts re-appear after restart [#369](https://github.com/majn/telegram-purple/issues/369)

### High:

- Supergroups re-sending old channel messages (probably related: #378 #396 #358 #351)	
- No windows build for 1.3.1 yet https://github.com/majn/telegram-purple/pull/397

		
### Very High:

- Secret chats cannot receive messages
- Secret chats "hole in seq"

 
### Unknown cause / Requires research

- Account disconnects
- Some chats do not exist / joining INVALID_PEER_ID
- Contact without name/username just phone number causes crash [#349](https://github.com/majn/telegram-purple/issues/349)

## FEATURES ordered by effort:
 
### Low:

- Support "FOREIGN" message flag for future pidgin versions
 
### Intermediate:

- Support adding users by @username
- Handle new invite link format https://github.com/majn/telegram-purple/issues/357
- Support global user search

		
### High:

- Support for sending "Stickers"
- Support for fetching past history on first login


 
 