# Cryptsetup

Configure number of tries `systemd-cryptsetup` gives user for enterering LUKS
password.

The value is defined in `cryptsetup_tries` variable (`0` is the default, which
means infinite number of tries).

## Motivation

Bugs:

- [BZ 2326489](https://bugzilla.redhat.com/show_bug.cgi?id=2326489) RFE: Handling of too many wrong LUKS password/passphrase attempts
- [BZ 2023122](https://bugzilla.redhat.com/show_bug.cgi?id=2023122) System fails to boot after disk password prompt
- [BZ 1381136](https://bugzilla.redhat.com/show_bug.cgi?id=1381136) Unable to clean restart/shutdown when enter the wrong luks password
- [systemd #38495: systemd-cryptsetup asking for password one less time than given by tries=N](https://github.com/systemd/systemd/issues/38495) github issue

Discussion:

- [Encrypted boot fails sometimes on Fedora 42](https://discussion.fedoraproject.org/t/encrypted-boot-fails-sometimes-on-fedora-42/152696)
- [No second attempt when entering wrong password for LUKS volume](https://bbs.archlinux.org/viewtopic.php?id=302572) bbs.archlinux.org
- [Fedora emergency mode after FDE LUKS failed password attempts](https://discussion.fedoraproject.org/t/fedora-emergency-mode-after-fde-luks-failed-password-attempts/187330)
