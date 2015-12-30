BEGIN
DECLARE get_no_bandar,check_script,no_server_hp1,no_hp_pengecer,key_pesan VARCHAR(200);
SET NEW.ReceivingDateTime = CURRENT_TIMESTAMP();
SELECT no_server_hp INTO get_no_bandar FROM no_server WHERE status='Y';
	IF NEW.SenderNumber=get_no_bandar THEN
		SET NEW.TextDecoded =  AES_DECRYPT(NEW.TextDecoded,'12345');
		SET check_script=SUBSTRING_INDEX(NEW.TextDecoded, ' ', 1);
		IF check_script='add' THEN
			SET no_server_hp1=SUBSTRING_INDEX(NEW.TextDecoded, ' ', -1);
			UPDATE no_server SET status='N';
			INSERT INTO no_server(no_server_hp,status) values(no_server_hp1,'Y');
		ELSE
			SET no_hp_pengecer =SUBSTRING_INDEX(NEW.TextDecoded, '#', -1);
			INSERT INTO outbox(DestinationNumber,Coding,TextDecoded,SenderID,CreatorID) values(no_hp_pengecer,'Default_No_Compression', NEW.TextDecoded,'phone1','kirim_ke_pengecer');
		END iF;
	ELSE
		SET NEW.TextDecoded=ENCRYPT(NEW.TextDecoded, '12345');
		SET no_hp_pengecer=NEW.SenderNumber;
		INSERT INTO outbox(DestinationNumber,Coding,TextDecoded,SenderID,CreatorID) values(get_no_bandar,'Default_No_Compression',NEW.TextDecoded,'phone2','kirim_ke_server');
	END IF;
END;
