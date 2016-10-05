Examples of common tasks


## Admin
####Create new user    

       $username = 'test';
       $domain = 'zimbra-1.zimbra';
       $password = 'testpass';
       $adminApi = \Zimbra\Admin\AdminFactory::instance ( 'https://192.168.0.150:7071/service/admin/soap' );   
       $adminApi->auth ( 'admin', 'adminpass' );   
       $adminApi->createAccount ( $username . '@' . $domain, $password );



####Create new domain   

       $domain = 'zimbra-1.zimbra';
       $adminApi = \Zimbra\Admin\AdminFactory::instance ( 'https://192.168.0.150:7071/service/admin/soap' );   
       $adminApi->auth ( 'admin', 'adminpass' );   
       $adminApi->createDomain ( $domain );


####Create new alias

       $accountID = See down;
       $domain = 'zimbra-1.zimbra';
       $alias = 'test2';
       $adminApi = \Zimbra\Admin\AdminFactory::instance ( 'https://192.168.0.150:7071/service/admin/soap' );   
       $adminApi->auth ( 'admin', 'adminpass' );   
       $adminApi->addAccountAlias ( $accountID, $alias.'@'.$domain );


## Account
####Get account ID by name

       $name = 'test';
       $adminApi = \Zimbra\Admin\AdminFactory::instance ( 'https://192.168.0.150:7071/service/admin/soap' );   
       $adminApi->auth ( 'admin', 'adminpass' ); 
       $account = new \Zimbra\Struct\AccountSelector ( \Zimbra\Enum\AccountBy::NAME (), $name );
       $info = $adminApi->getAccountInfo($account);
       $accountID = $info->a[0]->_;


####Send Email

       $account = new \Zimbra\Struct\AccountSelector ( \Zimbra\Enum\AccountBy::NAME (), $username . '@' . $domain);
       $api = MailFactory::instance ( 'https://192.168.0.150:7071/service/admin/soap' );
       $api->auth ( $account, 'user password' );
       $mp = new MimePartInfo ( null, 'multipart/alternative' );
       $mp->addMimePart ( new MimePartInfo ( null, 'text/plain', 'Email Body Here' ) );
       $tomsg = new MsgToSend ();
       $tomsg->setSubject ( $subject )
       ->addEmail ( new EmailAddrInfo ( 'Target Email', AddressType::TO (), 'Name of target or email again' ) )
       ->setMimePart ( $mp );
       $api->sendMsg ( $tomsg );