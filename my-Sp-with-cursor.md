CREATE PROCEDURE SP_PendingToReOrderItemReport(
   -- IN P_COMPANYCODE                    CHAR(3),
	IN	P_ITEMTYPECODE					CHAR(3),
	IN 	P_LOGICALWAREHOUSECODE			CHAR(8),
	IN  P_CREATIONTIMESTAMP          BIGINT 
)
	DYNAMIC RESULT SETS 1
P1: BEGIN
	DECLARE	V_ITEMTYPECODE			 CHAR(10);
	DECLARE	V_LOGICALWAREHOUSECODE	 CHAR(8);
	DECLARE	V_Project				 CHAR(20);
	DECLARE	V_EnteredDate			 DATE;
	DECLARE	V_LogwareDescription     VARCHAR(100);
	DECLARE	V_Subcode01				 CHAR(20);
	DECLARE	V_Subcode02				 CHAR(10);
	DECLARE	V_Subcode03				 CHAR(10);
	DECLARE	V_Subcode04				 CHAR(10);
	DECLARE	V_BasePrimaryQty	     DECIMAL(15,5);
	DECLARE	V_ReorderPoint		     DECIMAL(15,5);
	DECLARE	V_Display		     DECIMAL(15,5);
	DECLARE	V_ProductId				 CHAR(30);
    DECLARE V_WAREHOUSECODE           CHAR(8);
	DECLARE V_PRODUCTDES        CHARACTER(100);
	DECLARE V_PRODUCTIMG        CHARACTER(100);
	
	DECLARE V_EXITCODE              INTEGER DEFAULT 0;
	DECLARE V_LINENO                INTEGER DEFAULT 0;  
	
	
	-- Declare cursor
DECLARE DBNCur CURSOR WITH RETURN for
select  d.sub1,d.sub2,d.sub3 ,d.reorder,d.BasPriQty,d.lonDes,d.code,d.PrdDes,d.reorder- d.BasPriQty  FROM

         (select  lnk.SUBCODE01 as sub1,lnk.SUBCODE02 as sub2,lnk.SUBCODE03 as sub3 ,lnk.REORDERPOINT as reorder,
             sum(bl.BASEPRIMARYQUANTITYUNIT) as BasPriQty,lw.LONGDESCRIPTION as lonDes,lw.code as code 
           ,concat(concat(trim(concat(concat(trim(lnk.SUBCODE01),'-'),lnk.SUBCODE02) ),'-'),lnk.SUBCODE03) as PrdDes
           from ITEMWAREHOUSELINK lnk 
          left join  LOGICALWAREHOUSE lw on
          lnk.LOGICALWAREHOUSECODE=lw.CODE 
          left JOIN BALANCE bl ON 
          lnk.SUBCODE01=bl.DECOSUBCODE01 and lnk.SUBCODE02=bl.DECOSUBCODE02 and lnk.SUBCODE03 =bl.DECOSUBCODE03
          where lnk.ITEMTYPECODE= P_ITEMTYPECODE  and lnk.LOGICALWAREHOUSECODE= P_LOGICALWAREHOUSECODE
          and bl.ITEMTYPECODE= P_ITEMTYPECODE  and bl.LOGICALWAREHOUSECODE= P_LOGICALWAREHOUSECODE --and reorder-BasPriQty > 0
          group by (lnk.SUBCODE01,lnk.SUBCODE02,lnk.SUBCODE03 ,lnk.REORDERPOINT,
        --bl.BASEPRIMARYQUANTITYUNIT,
          lw.LONGDESCRIPTION,lw.code ,concat(concat(trim(concat(concat(trim(lnk.SUBCODE01),'-'),lnk.SUBCODE02) ),'-'),lnk.SUBCODE03))  
) d
 where 
d.reorder- d.BasPriQty > 0
;

DECLARE CONTINUE HANDLER FOR NOT FOUND SET V_EXITCODE = 1; 
--DELETE FROM WRKPENDINGTORPT;
SET V_EXITCODE = 0;  	
	
OPEN DBNCur;
FETCH DBNCur INTO V_Subcode01,V_Subcode02,V_Subcode03,V_ReorderPoint,
V_BasePrimaryQty,V_LogwareDescription,V_WAREHOUSECODE,V_ProductId,V_Display 
	;
	
WHILE (V_EXITCODE = 0) DO  

SET V_LINENO = V_LINENO + 1; 

--SELECT Subcode01,Subcode02 INTO V_Style,V_Buyer
--FROM SalesorderLine
--Where ProjectCode=V_Project
--Fetch First Row Only;
--SET V_ProductId	=NULL;
--SET V_PRODUCTDES	= NULL;
 
SELECT LONGDESCRIPTION  INTO V_PRODUCTDES 
 from product 
where
SUBCODE01=V_Subcode01 and SUBCODE02=V_Subcode02 and SUBCODE03 =V_Subcode03 --and SUBCODE04=V_Subcode04
 FETCH FIRST ROW ONLY;	
 
SELECT AB.LINK 
INTO V_PRODUCTIMG
from  product Pr Left join 
ABSMULTIMEDIADEPENDENT AB
on 
PR.ABSUNIQUEID=AB.FATHERID
where
SUBCODE01=V_Subcode01 and SUBCODE02=V_Subcode02 and SUBCODE03 =V_Subcode03 --and SUBCODE04=V_Subcode04
 FETCH FIRST ROW ONLY;	
 



Insert Into WRKPENDINGTORPT(
        CreationTimeStamp,
       LINE       ,    
       --EXPIRATIONDATE    ,
        ITEMTYPE ,
        SUBCODE01 ,
        SUBCODE02    ,
        SUBCODE03     ,
        BASICPRIMRYQTY  ,
        LOGWAREDESCRIPTION , 
        WARECODE  ,
       PRODUCTID ,
        PRODUCTIMAGE  ,
       PRODUCTDES,DISPLAY,
        REORDERPOINT   
	)
	
Values(P_CreationTimeStamp,V_LINENO,P_ITEMTYPECODE,
    
	V_Subcode01,V_Subcode02,V_Subcode03,V_BasePrimaryQty,V_LogwareDescription,
	V_WAREHOUSECODE,V_ProductId,V_PRODUCTIMG,V_PRODUCTDES,V_Display ,
	V_ReorderPoint
	
);

SET V_EXITCODE = 0;  
FETCH DBNCur INTO V_Subcode01,V_Subcode02,V_Subcode03,V_ReorderPoint,
V_BasePrimaryQty,V_LogwareDescription,V_WAREHOUSECODE,V_ProductId,V_Display  ;
	
END WHILE;  

CLOSE DBNCur;

COMMIT;
END P1