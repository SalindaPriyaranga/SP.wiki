method executeCallableGCI(Vector aBeans,ExtendedQueryBean aExQB,GenericBean aParameter)  
	


	use aBeans as a collection like that GenericBean
	
	set vCompanyCode to aParameter CompanyCode as String
 	set vDivisionCode to aParameter DivisionCode as String
	set vCode to aParameter Code as String
	
	set vCreationTimeStamp to aParameter CreationTimeStamp as long
	
	log "-------------- executeCallableGCI running 1"
	
	log "vCode------------"+vCode


	

	invoke setTransactionTimeout on me using vCompanyCode as parameters
	create object GenericBean in vGB
	if aExQB <> null then
		set vGB to results of invoke getUserData on aExQB
	endif
	if size of aBeans > 0 then
	   set vGBValue to element of aBeans at position 0
	endif
	create object Vector in vSelectedBeans
	create object Vector in vSk
	create object GenericBean in vBean
	set vIndex to 0
	set vIndex1 to 1
	set vCode1 to ""
	set vCode2 to ""
	set vCode3 to ""
	set vCode4 to ""
	set vCode5 to ""
	set vCode6 to ""
	set vCode7 to ""
	set vCode8 to ""
	set vCode9 to ""
	set vCode10 to ""
	

	while vIndex < size of aBeans do
		set vBean to element of aBeans at position vIndex
        
		set vChoose to vBean Chooser as boolean
		if vChoose then
		    collect in vSelectedBeans vBean
			log "vBean----------------------"+vBean
			collect in vSk vBean Code as String
			if vIndex1 = 1 then
				set vCode1 to vBean Code as String
			endif
			if vIndex1 = 2 then
				set vCode2 to vBean Code as String
			endif
			if vIndex1 = 3 then
				set vCode3 to vBean Code as String
			endif
			if vIndex1 = 4 then
				set vCode4 to vBean Code as String
			endif
			if vIndex1 = 5 then
				set vCode5 to vBean Code as String
			endif
			if vIndex1 = 6 then
				set vCode6 to vBean Code as String
			endif
			if vIndex1 = 7 then
				set vCode7 to vBean Code as String
			endif
			if vIndex1 = 8 then
				set vCode8 to vBean Code as String
			endif
			if vIndex1 = 9 then
				set vCode9 to vBean Code as String
			endif
			if vIndex1 = 10 then
				set vCode10 to vBean Code as String
			endif

			

			set vIndex1 to vIndex1 + 1
		endif
		set vIndex to vIndex + 1
	enddo
	if size of vSelectedBeans > 1 then
		error ENBASLOT0007 subst "You are authorize to select only one invoice"
	endif
	log "vCode1------"+vCode1
	log "vCode2------"+vCode2
	log "vCode3------"+vCode3
	log "vCode4------"+vCode4
log "-------------- executeCallableGCI running 2"
 %java
      //Get connection 
      Connection vCon = getConnection();
      //Declare CallableStatement Object
      CallableStatement vCstmt = null;
      try 
      {                                   
         vCstmt = vCon.prepareCall("{call SP_BILLOFEXCHANGE_GCI(?,?,?,?,?,?,?,?,?,?,?,?,?)}");
		 vCstmt.setString(1,vCompanyCode);	
		 vCstmt.setString(2,vDivisionCode);	
         vCstmt.setLong(3,vCreationTimeStamp);
		 vCstmt.setString(4,vCode1);
		 vCstmt.setString(5,vCode2);
		 vCstmt.setString(6,vCode3);
		 vCstmt.setString(7,vCode4);
		 vCstmt.setString(8,vCode5);
		 vCstmt.setString(9,vCode6);
		 vCstmt.setString(10,vCode7);
		 vCstmt.setString(11,vCode8);
		 vCstmt.setString(12,vCode9);
		 vCstmt.setString(13,vCode10);

		 vCstmt.executeUpdate();
      }
      catch(Exception vEx)
      {
         vEx.printStackTrace();
      }
      finally
      {
         try{if(vCstmt != null){vCstmt.close();vCstmt = null;}}catch (Exception vExc){}
         try{if(vCon != null){vCon.close();vCon = null;}}catch(Exception vExc){}
      }
   java%
log "-------------- executeCallableGCI running 3"

end