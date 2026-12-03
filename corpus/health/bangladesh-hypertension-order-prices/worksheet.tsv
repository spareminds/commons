Two-medicine budget worksheet (nominal Tk)	Amlodipine 5 mg	Losartan potassium 50 mg	Combined
Enter planned number of tablets			
Enter comparable quoted Tk per tablet			
Study price (Tk per tablet, July–August 2020)	1	8	
Order cost at quote (Tk)	=IF(COUNT(B2)<>1,"",IF(OR(B2<0,INT(B2)<>B2),"",IF(B2=0,0,IF(COUNT(B3)<>1,"",IF(B3<0,"",ROUND(B2*B3,2))))))	=IF(COUNT(C2)<>1,"",IF(OR(C2<0,INT(C2)<>C2),"",IF(C2=0,0,IF(COUNT(C3)<>1,"",IF(C3<0,"",ROUND(C2*C3,2))))))	=IF(COUNT(B5:C5)=2,SUM(B5:C5),"")
Order cost at study price (Tk)	=IF(COUNT(B2)<>1,"",IF(OR(B2<0,INT(B2)<>B2),"",ROUND(B2*B4,2)))	=IF(COUNT(C2)<>1,"",IF(OR(C2<0,INT(C2)<>C2),"",ROUND(C2*C4,2)))	=IF(COUNT(B6:C6)=2,SUM(B6:C6),"")
Extra cost versus study price (Tk, negative means lower)	=IF(COUNT(B5:B6)=2,B5-B6,"")	=IF(COUNT(C5:C6)=2,C5-C6,"")	=IF(COUNT(B7:C7)=2,SUM(B7:C7),"")
Enter optional separate nontransferable line caps (Tk)			
Extra funding with those separate caps (Tk)	=IF(COUNT(B5,B8)<>2,"",IF(B8<0,"",MAX(0,B5-B8)))	=IF(COUNT(C5,C8)<>2,"",IF(C8<0,"",MAX(0,C5-C8)))	=IF(COUNT(B9:C9)=2,SUM(B9:C9),"")
Enter optional available common budget in D10 (Tk)			
Extra funding with that common budget (Tk)			=IF(COUNT(D5,D10)<>2,"",IF(D10<0,"",MAX(0,D5-D10)))
Extra funding if capped at each study-price line (Tk)	=IF(COUNT(B7)=1,MAX(0,B7),"")	=IF(COUNT(C7)=1,MAX(0,C7),"")	=IF(COUNT(B12:C12)=2,SUM(B12:C12),"")
Amlodipine tablets per losartan at break-even (both lines used)			=IF(COUNT(B3:C3)<>2,"",IF(MIN(B3:C3)<0,"",IF(AND(B3=B4,C3=C4),"Any mix",IF((B3-B4)*(C3-C4)<0,-(C3-C4)/(B3-B4),"No positive break-even ratio"))))
Planned amlodipine tablets per losartan			=IF(COUNT(B6:C6)<>2,"",IF(C2=0,"Undefined",B2/C2))
			
Historical worked example (six EDCL orders)	Amlodipine 5 mg	Losartan potassium 50 mg	Combined
Tablets	65000500	27548700	
Order price (Tk per tablet)	2.5	4.65	
Study price (Tk per tablet)	1	8	
Order cost (Tk)	=B17*B18	=C17*C18	=IF(COUNT(B20:C20)=2,SUM(B20:C20),"")
Study-price estimate (Tk)	=B17*B19	=C17*C19	=IF(COUNT(B21:C21)=2,SUM(B21:C21),"")
Extra cost versus study price (Tk)	=B20-B21	=C20-C21	=IF(COUNT(B22:C22)=2,SUM(B22:C22),"")
Extra funding if capped at each study-price line (Tk)	=MAX(0,B22)	=MAX(0,C22)	=IF(COUNT(B23:C23)=2,SUM(B23:C23),"")
Extra funding if common budget equalled combined study estimate (Tk)			=MAX(0,D22)