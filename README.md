# Power-BI-Asssignment_2
DAX & Data Visualization

Download and import these files into Power BI: List of Orders, Order Details, Sales target.

Go to Model View and establish relationships between the tables using common columns such as Order ID and Category, according to the available data.

Create calculated columns:  create these three columns- 1.Category Type (= 'Order Details'[Category] & " - " &'Order Details'[Sub-Category])                  2.Revenue (='Order Details'[Amount] * 'Order Details'[Quantity])                                                                                                                                                                                                                                                                          3.Sales Category =IF('Order Details'[Amount] > Average Amount, "Above Average",  "Below Average") [Average Amount calculated using New Measure ; Average Amount =CALCULATE(AVERAGE('Order Details '[Amount]),ALL('Order Details '))]

Create calculated measures: Using New Measure calculated 1.Order Count =DISTINCTCOUNT('Order Details'[Order ID])                                                                                                                2.Average Profit Delhi =CALCULATE(AVERAGE('Order Details'[Profit]),'List of Orders'[State] = "Delhi")                                                                  3.YTD Sales  [ first created a Date Table using min date and max date : ( Date Table = ADDCOLUMNS(CALENDAR([Min_date],[Max_date]),"Year",YEAR([Date]),"Month_Name",FORMAT([Date],"MMMM"),"Day_Name",FORMAT([Date],"DDDD"))) , then find the Total sales (= SUM('Order Details '[Amount]))         YTD Sales  = TOTALYTD([Total sales],'Date Table'[Date]) ]

Create the visualizations:  Go to Report View and Select the appropriate visual from the Visualizations panel and drag the required fields into it.
