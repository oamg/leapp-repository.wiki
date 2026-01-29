Here's a quick how-to guide on upgrading CentOS Stream 9 to CentOS Stream 10.

If you don't have a CentOS Stream 9 system handy and you'd just like to try the upgrade out, you can quickly spin up a CentOS Stream 9 Vagrant box https://portal.cloud.hashicorp.com/vagrant/discover/centos/stream9.
```shell
# cat /etc/os-release  # verify you're running CentOS Stream 9
# yum repolist  # check that you've got BaseOS and AppStream repos enabled
# dnf install -y leapp-upgrade  # leapp is available in the CentOS Stream 9 AppStream repository
# leapp preupgrade  # perform the pre-upgrade analysis
# less /var/log/leapp/leapp-report.txt  # look at the pre-upgrade analysis result to see if there's any required action before proceeding with the upgrade ("inhibitors" have to be resolved)
# leapp upgrade  # after resolving all issues reported by the pre-upgrade analysis, proceed with preparing the system for the upgrade
# reboot  # the actual system upgrade starts after the reboot
# cat /etc/os-release  # verify the system has been upgraded to CentOS Stream 9
# uname -r  # check that the kernel running is `el10`
```
After ensuring the system has been upgraded to CentOS Stream 9, perform the following post-upgrade steps:
```shell
# cat /etc/dnf/dnf.conf | grep -E "exclude"  # take a look at what packages are excluded from dnf transations - there's likely going to be leapp
# dnf config-manager --save --setopt exclude=''  # remove leapp from the exluded packages
# dnf remove $(rpm -qa | grep \.el9 | grep -vE 'gpg-pubkey|libmodulemd')  # remove leftover CentOS Stream 9 packages
# dnf remove leapp-deps-el10 leapp-repository-deps-el10 -y  # remove leapp "meta" packages
# grubby --info ALL  # display bootloader entries
# grubby --remove-kernel=0  # in case there's still a CentOS Stream 9 entry, remove it (in this example command the entry has index 0)
```