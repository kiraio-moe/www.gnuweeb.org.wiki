# Welcome to the [GNU/Weeb](https://gnuweeb.org "GNU/Weeb") wiki!

**We are working to build community through Open Source community**

We're an enthusiastic community with high dedication to Free Open Source Software (FOSS). We also like Anime (well, you've seen the name). We will always try to provide the best possible contributions to the community through our projects.

## History

> This document will be updated as soon as there is a legitimate party who cares to tell the story of history of this community.

I don't really know the history of this community. I will write as much as I know.

This community firstly appeared on Telegram @GNUWibu. This community was firstly created by @mnabila. It was named GNU/Wibu. I knew this group from @GNULinuxIndonesia group.

Someone with username @ddrm_phrase sent this message at 8 February 2020, 6:35 PM (GMT+7).

> Ijin share #oot min, kalo gak boleh hapus aja, hehe. Monggo yg merasa _users UNIX like_ dan merasa wibu, silahkan _join_. _Let's be the real vvibu together_ :grin:  
> @GNUWibu  
> -- @ddrm_phrase

> Permission to share #oot admin (_min_), if it's not allowed just delete it, hehe. Please (_Monggo_ [jw]) who feel LINUX like users and a Weaboo (_Wibu_), come join in. Let's be the real _vvibu_ (Weaboo) together :grin:  
> @GNUWibu  
> -- @ddrm_phrase

You can see the message here: https://t.me/GNULinuxIndonesia/424682

I was not a highly active member in this community, I was just a lonely soul and not really interested in the conversation. I didn't have much time to communicate with this community.

Several months later, I don't really know what was going during that time. I just saw @Ryne4S as the group owner, and several members who I know had left the group, some of them are @rLapz, @mnabila (yes the group creator), (some people I've forgotten their username).

And everything went well after that. I don't really care about, though.

Timeline history:
- 13 March 2021 - @Ryne4S changed the group username to @GNUWeeb (previously @GNUWibu).
- 21 March 2021 - We bought a domain name [gnuweeb.org](https://gnuweeb.org "gnuweeb.org").
- 26 March 2021 - We created @GNUWeebTDD Telegram group. This group is where the open source software development discussion is going.
- 21 May 2021 - @nrudesu created a Discord server for GNUWeeb (https://discord.gg/RjFjhzEH9c).

See also: First public message on GNUWeeb Telegram group: https://t.me/GNUWeeb/1

-- Ammar F (@ammarfaizi2) 

## Group Rules

#### Things you should know when joining GNU/Weeb

1. Use common sense. [[3]](#pun3 "Punishment No. 3")
2. Most of the members here are Indonesians, hence Bahasa Indonesia and English language are allowed. [[1]](#pun1 "Punishment No. 1")
3. No harsh words or slurs allowed, words like "fuck, shit" are okay within boundaries. [[1]](#pun1 "Punishment No. 1") [[2]](#pun2 "Punishment No. 2") [[3]](#pun3 "Punishment No. 3")
4. Don't spam stickers nor messages. [[2]](#pun2 "Punishment No. 2") [[3]](#pun3 "Punishment No. 3")
5. You can promote your groups or channels on Saturday and Sunday GMT+07, as long as it's SFW, not a crypto or scam, and **NOT A WHATSAPP GROUP**. [[1]](#pun1 "Punishment No. 1") [[3]](#pun3 "Punishment No. 3")
6. No NSFW allowed except if you have already given permission or the admins are asking for it. [[2]](#pun2 "Punishment No. 2") [[3]](#pun3 "Punishment No. 3")
7. Don't send sketchy and/or spam links (for instance referral links). [[3]](#pun3 "Punishment No. 3")
8. Debate is encouraged.
9. Be polite and have fun, you can talk about OOT stuff here (except **KPOP**).
10. If you see someone is not abiding the rules, /report them and wait until admins come to handle.

#### Punishments
<ol>
  <li name="pun1">Will get called out from admins.</li>
  <li name="pun2">/warn, 5 warns = mute</li>
  <li name="pun3">/tmute, /mute, /ban</li>
</ol>

#### GNU/Weeb Debate Ethics

1. Make argument as casual and easy to understand as possible, so others can comprehend.
2. Don't trash talk, it really isn't a strong argument.
3. Be responsible for what you say.

#### GNU/Weeb Admins
- [@ddrm_phrase](https://t.me/ddrm_phrase "@ddrm_phrase")
- [@lappretard](https://t.me/lappretard "@lappretard")
- [@ammarfaizi2](https://t.me/ammarfaizi2 "@ammarfaizi2")
- [@nrudesu](https://t.me/nrudesu "nrudesu")

Go to [@GNUNetwork](https://t.me/gnunetwork "@GNUNetwork") for more channels.

#### GNU/Weeb Notes

If you have anything to say about our group, feel free to contact [@Ryne4S](https://t.me/Ryne4S "@Ryne4S").

## Coding Standard

### Commit Rules

1. Commit in **MUST** contain a real email address.
2. Commit in pull request **MUST** be signed with GPG (GNU Privacy Guard). You can ask the maintainer to sign your commit via pacthes if you don't want to sign it yourself.  
For further information, see:
    - https://docs.github.com/en/github/authenticating-to-github/telling-git-about-your-signing-key
    - https://docs.github.com/en/github/authenticating-to-github/signing-commits
3. Commit message **SHOULD** contain explanation about the changes.
4. Commits **MUST** always contain "Signed-off-by" tag with corresponding email address (except for merge commit. Merge commit may not have sign-off).

    Commit format will be like this:
    
        Title
        
        Description about your changes.
        
        Signed-off-by: Your Name <your@email.com>
    
    Example:
    > commit b0979d16ec3357d03a3396b8c0658f7bcaceb943
    >
    > Author: Ammar Faizi \<ammarfaizi2@gmail.com\>
    >
    > Date: Thu Dec 17 09:06:44 2020 +0700

        server: Fix wrong size of memset
        
        The size passed to memset was wrong because the array argument was actually a decayed pointer.  
        Fix this by multiplying the sizeof(*ptr) with the number of elements in the array.

        Signed-off-by: Ammar Faizi <ammarfaizi2@gmail.com>
  
    Extra: Commit message should be word wrapped 72 chars. Somethings should not be word-wrapped, they maybe some kind of quoted text like long compiler error messages, oops reports or whatever. Things that have a certain specific format.
  
5. We follow the Linux kernel coding style: https://www.kernel.org/doc/html/v5.10/process/coding-style.html
6. If you send your patch via email, please add `Cc: GNU/Weeb Mailing List <gwml@gnuweeb.org>` in the commit and email message `To:` or CC list.  
See also: https://www.kernel.org/doc/html/v5.10/process/index.html

### Frequently Used Tags

Tags must be post-fixed by `:`

- `Signed-off-by`: Certifies that you wrote it or otherwise have the right to pass it on as an open-source patch.
- `Acked-by`: Tag indicates if a person was not directly involved in the preparation or handling of a patch but wishes to signify and record their approval of it the they can arrange to have an Acked-by line. Acked-by doesn't necessarily indicate acknowledgement of the entire patch.
- `Tested-by`: tag indicates that the commit has been successfully tested (in some environment) by the person named. This tag informs maintainers that some testing has been performed, provides a means to locate testers for future patches, and ensures credit for the testers.  
- `Reviewed-by`: tag is a statement of opinion that the commit is an appropriate modification of the kernel without any remaining serious technical issues. Any interested reviewer (who has done the work) can offer a Reviewed-by tag for a patch.
- `Reported-by`: tag gives credit to people who find bugs and report them and it hopefully inspires them to help us again in the future. Please note that if the bug was reported in private, then ask for permission first before using the Reported-by tag.
- `Co-authored-by`: or Co-developed-by: tag states that the commit was co-created by multiple developers; it is a used to give attribution to co-authors (in addition to the author attributed by the From: tag) when several people work on a single patch.
- `Suggested-by`: tag indicates that the commit idea is suggested by the person named and ensures credit to the person for the idea.
- `Fixes`: tag indicates that the commit fixes an issue in a previous commit, issue, or discussion.
- `Link`: tag indicates relevant reference of the commit.
- `Cc`: indicates that the commit author want to notify the CC'ed party.

Other similar tags may be used as well.
