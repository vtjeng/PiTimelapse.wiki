## Running a script automatically

* When connected to network: Place the file in `etc/network/if-up.d/ipmailer`
* At startup / regular intervals: `crontab -e` 

## Script to send mail

Install `php` on your Raspberry Pi.

    sudo apt-get install php5

Configure your `ssmtp.conf` file at `/etc/ssmtp/ssmtp.conf`. Example contents:

    #
    # Config file for sSMTP sendmail
    #
    # The person who gets all mail for userids < 1000
    # Make this empty to disable rewriting.
    root=your_user@gmail.com
    
    # The place where the mail goes. The actual machine name is required no 
    # MX records are consulted. Commonly mailhosts are named mail.domain.com
    mailhub=smtp.gmail.com:587
    
    # Where will the mail seem to come from?
    rewriteDomain=yolo.swag
    
    # The full hostname
    hostname=raspberrypi
    
    UseTLS=Yes
    UseSTARTTLS=Yes
    
    AuthUser=your_user
    AuthPass=your_password
    # Are users allowed to set their own From: address?
    # YES - Allow the user to specify their own From: address
    # NO - Use the system generated From: address
    FromLineOverride=YES

Send information in your `php` script. Example contents:

    <?php
    	$str = shell_exec("iwconfig && ifconfig");
    
    	$to      = 'me@mydomain.com';
    	$subject = 'Raspberry Pi IP information';
    	$message = $str;
    	mail($to, $subject, $message);
    ?>
