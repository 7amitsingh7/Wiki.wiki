In Exchange Server high availability infrastructure setup, you might need to remove a node in the [Database Availability Group (DAG)](https://www.stellarinfo.com/article/exchange-database-availability-groups.php) due to reasons, such as failure, upgrade, or incompatibility. In this article, we will be going through the process to remove the master Exchange Server 2019 where all the emails are directed from outside and contains the active copies of your data.

## Process to Uninstall Master Exchange Server

Well, you can’t just [decommission the Exchange Server](https://www.stellarinfo.com/blog/how-to-decommission-exchange-server-after-migration-to-office-365/) as it will not smoothly remove the Exchange Server configuration from the Active Directory Schema and not clean up the Active Directory. Residues will remain there and you need to manually remove them using the ADSI Edit tool. Using this tool is risky as you will be touching the schema directly. If you commit any mistake, then there is no undo button and consequences could be catastrophic. So, before you start removing the server, there are some things you need to ensure and do. Here’s the complete process to smoothly uninstall an Exchange Server.

## Move the databases on another server

When having a Database Availability Group (DAG) setup, you would have an active copy of database on a server and a copy on another server. You need to do a switchover/failover to other member in the group or the selected server. To do so, you need to use the following command in the Exchange Management Shell (EMS).

`Move-ActiveMailboxDatabase -Server <source> -ActiveOnServer <destination server>`

![Move-ActiveMailboxDatabase](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/1-Move-ActiveMailboxDatabase.png)

If you don’t have any preference, you can leave the command (see below) and it will identify a suitable contender.

`Move-ActiveMailboxDatabase -Server <source>`

![Move-ActiveMailboxDatabase -Server](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/2-Move-ActiveMailboxDatabase-Server.png)
 
The above command will move all the active mailboxes from the specified server to the designated server.

## Create the receive connectors

Receive connectors are not saved in the configuration in the Active Directory Schema and are unique to each server in the group. For this reason, you need to recreate the receive connectors in the new server (the same as the current server). If you remove the current server, anything relaying to the Exchange Server will fail.

Open the [Exchange Admin Center (EAC)](https://www.stellarinfo.com/blog/how-to-access-exchange-admin-center/) on the current server and document the custom receive connectors. Then, open the EAC on the new server and go to Mail Flow > Receive Connectors to recreate the connectors.

![Create the receive connectors](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/3-Create-the-receive-connectors.png)

## Change direction of email and devices

Since the server will be removed and if the emails from outside are redirected to it, you need to involve the network team to change the router configuration. Anything, which is being passed to port 25 and other ports on the network to the current server IP, needs to be changed to the IP address in question.

If you have multifunctional devices, these need to be routed also to the new server. Printers/scanners or other devices or machines that relay emails should be pointing to the new server so that when the current server is switched off, it will not impact the devices.

## Remove the server from DAG 

You need to remove the current server from the Database Availability Group (DAG). This will put the server as a standalone server. For this, you need to first confirm that there are no active copies of databases by using the below command.

`Get-MailboxDatabaseCopyStatus`

![Get-MailboxDatabaseCopyStatus](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/4-Get-MailboxDatabaseCopyStatus.png)
 
If there are any, you can use the following command to remove them.

`Get-MailboxDatabaseCopyStatus -Server "<server name>" | Remove-MailboxDatabaseCopy -Confirm:$false`

![Get-MailboxDatabaseCopyStatus -Server](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/5-Get-MailboxDatabaseCopyStatus-Server.png)
 
To remove the server from DAG, use the command as given below.

`Remove-DatabaseAvailabilityGroupServer -Identity "<dag name>" -MailboxServer "<server name to remove" -ConfigurationOnly -Confirm:$false`

![remove the server from DAG cmd](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/6-remove-the-server-from-DAG-cmd.png)
 
## Uninstall the server

At this stage, the server is not being used, mail flow is passing through the other server, and there are no active databases. Now, you can uninstall the Exchange Server. For this, go to Programs and Features and decommission the server. The readiness checks will complete and allow you to proceed.

![Uninstall the server](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/7-Uninstall-the-server.png)
 
Once this is complete, you might be asked to reboot the server to complete the uninstall process. After this, you can shut down the server and decommission the physical server or remove the server from the hypervisor.

![complete the uninstall process](https://www.stellarinfo.com/blog/wp-content/uploads/2023/08/7-complete-the-uninstall-process.png)
 
## To Conclude

Above, we have discussed the procedure to remove an active Exchange Server safely. However, you cannot predict issues that might occur during the removal of the member, which would cause orphaned data or databases on the removed server. In such a case, you can take the help of [EDB to PST Converter](https://www.stellarinfo.com/email-repair/edb-pst-converter.php) tool to migrate the database with no data loss. With this application, you can open multiple EDB files of any size and from any version of Exchange Server. You can granularly export the EDB data to PST and other file formats. In this case, you can export directly to a live Exchange Server. The software can help you export all your data from the failed server directly to the live Exchange Server or Office 365.