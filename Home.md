* URL:http://168.61.10.10:8082/mcrm/api/groovynoauth/fsp/cust/custgroup/operateGroup
* METHOD:POST
* PARAMS:
   >empId:员工号
   >groupId:分组ID(新建分组时不需要传)
   >includeCustIdList: 添加客户Id列表
   >excludeCustIdList: 删除客户Id列表
   >includeCustSearchReq : 搜索条件 （如果includeCustIdList为空，新建/编辑时客户列表通过此搜索条件来选择）
       >searchTypeReq:搜索方式(FromWdsListErea:从热词列表搜索，FromAssociatedErea：从下拉联想搜索，FromFullTextType：匹配的全字符)
       >paramsReqList:标签组合筛选条件
       >filtersReq:过滤条件(filterType字段为过滤条件枚举，CustomType：客户性质，RiskLvl：风险等级，Rights：已开通业务，CustClass：客户类
         型，Unrights：可开通业务)
       >sortsReqList:排序条件（SortType为排序字段，Aset：总资产，OpenDt：开户时间，Fee：佣金率；SortDirection为排序顺序，asc：正序，desc：
         倒序）
       >enterType:进入客户池的方式(businessCustPool:业务目标客户池，searchCustPool：搜索标签客户池，performanceCustPool:业绩目标客户池)
* REQUEST SAMPLE:

1. 客户列表选择部分客户，选择客户分组菜单，
   在分组table里，选择一个分组，保存，将custId以数组形式塞进includeCustIdList，excludeCustIdList不传
   或者传null，到时候问后台,加上groupId

2. 客户列表选择部分客户，选择客户分组菜单，
   选择添加到新建分组，保存，则创建一个新分组，将custId以数组形式塞进includeCustIdList，excludeCustIdList不传
   或者传null，到时候问后台，groupId为空

3. 客户列表全选所有客户，选择客户分组菜单，
   在分组table里，选择一个分组，保存，忽略includeCustIdList,将筛选条件原封不动的回传给后台，
   塞进includeCustSearchReq

4. 在分组列表界面，选择新建分组，搜索联想客户，将联想出来的客户添加到table中，同时添加到
   新增数组里addCustomerToGroupArray, 然后当从table里面删除客户时，先判断addCustomerToGroupArray里面
   是否存在这个custId，存在则从addCustomerToGroupArray中删除，不然将custId塞进excludeCustIdList，
   groupId不传，加上groupName，groupDesc，然后传给后台。

5. 在分组列表界面，选择编辑分组或者查询分组信息，搜索联想客户，将联想出来的客户添加到table中，同时添加到
   新增数组里addCustomerToGroupArray,然后当从table里面删除客户时，先判断addCustomerToGroupArray里面
   是否存在这个custId，存在则从addCustomerToGroupArray中删除，不然将custId塞进excludeCustIdList，
   加上groupId，加上groupName，groupDesc，然后传给后台。

6. 还有如果我在编辑分组或者新建分组的时候，通过搜索条件，不断添加，一共添加了100个客户到当前分组，
   删除了当前拥有的所有的客户，那么还是传includeCustIdList和excludeCustIdList？
   因为这时候就算是一万个，也没有搜索条件includeCustSearchReq可以传，
   估计要做限制，最多限制添加多少客户，不然接口会慢吧。