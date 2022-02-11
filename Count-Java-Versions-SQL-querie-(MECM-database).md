SELECT

DisplayName0,

Count (Distinct v_R_System.ResourceID) as 'Client Count'

FROM

dbo.v_Add_Remove_Programs INNER JOIN

dbo.v_R_System ON dbo.v_Add_Remove_Programs.ResourceID = dbo.v_R_System.ResourceID

WHERE

(dbo.v_Add_Remove_Programs.DisplayName0 LIKE '%java%') AND (dbo.v_Add_Remove_Programs.DisplayName0 NOT LIKE '%Microsoft%') AND (dbo.v_Add_Remove_Programs.DisplayName0 NOT LIKE '%Updater%')

Group By DisplayName0

Order By Count(*) desc
