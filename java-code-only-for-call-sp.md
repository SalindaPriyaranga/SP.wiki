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