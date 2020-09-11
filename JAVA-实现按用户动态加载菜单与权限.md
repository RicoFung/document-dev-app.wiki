## MENU
#### SQL:
```
SELECT T.*
  FROM (SELECT M.TC_ROWID AS TC_MENU_ROWID,
               P.TC_ROWID,
               P.TC_PARENT_ROWID,
               M.TC_PERMISSION_ROWID,
               M.TC_CODE,
               M.TC_NAME,
               M.TC_NAME_TW,
               M.TC_NAME_EN,
               M.TC_URL,
               P.TC_URL1,
               P.TC_URL2,
               P.TC_LEVEL,
               M.TC_ICON_CLS,
               M.TC_SHOW_FLAG,
               M.TC_ORDER,
               ROW_NUMBER() OVER(ORDER BY M.TC_ROWID DESC) RN
          FROM TB_MENU_0A M
         INNER JOIN TB_PERMISSION_0A P
            ON M.TC_PERMISSION_ROWID = P.TC_ROWID
         INNER JOIN TB_ROLE_PERMISSION_MAPPING_0A RPM
            ON P.TC_ROWID = RPM.TC_PERMISSION_ROWID
         INNER JOIN TB_ROLES_0A R
            ON RPM.TC_ROLE_ROWID = R.TC_ROWID
         INNER JOIN TB_USER_ROLE_MAPPING_0A URM
            ON R.TC_ROWID = URM.TC_ROLE_ROWID
         INNER JOIN TB_USER_INFO_0A U
            ON URM.TC_USER_INFO_ROWID = U.TC_ROWID
         WHERE 1 = 1
         START WITH M.TC_CODE = '藏品管理系统'
        CONNECT BY PRIOR M.TC_ROWID = M.TC_PARENT_ROWID
               AND U.TC_CODE = #{tcUserCode}
         GROUP BY M.TC_ROWID,
                  P.TC_ROWID,
                  P.TC_PARENT_ROWID,
                  M.TC_PARENT_ROWID,
                  M.TC_PERMISSION_ROWID,
                  M.TC_CODE,
                  M.TC_NAME,
                  M.TC_NAME_TW,
                  M.TC_NAME_EN,
                  M.TC_URL,
                  P.TC_URL1,
                  P.TC_URL2,
                  P.TC_LEVEL,
                  M.TC_ICON_CLS,
                  M.TC_SHOW_FLAG,
                  M.TC_ORDER) T
 WHERE T.RN > 0
 ORDER BY T.TC_ORDER
```
#### JAVA:
```
	/**
	 * 按用户获取菜单
	 * @param tcUserCode
	 * @return
	 * @throws JsonProcessingException
	 */
	public ArrayNode queryMenuByTcUserCode(String tcUserCode) throws JsonProcessingException
	{
		List<TbMenu0a> menuList = new ArrayList<TbMenu0a>();
		List<ObjectNode> menuNodeList = new ArrayList<ObjectNode>();
		// 获取根节点rowid
		Long rootTcRowid = tbMenu0aDao.getTcRowidByTcCode("藏品管理系统");
		// 转换并构建节点树
		menuList = tbMenu0aDao.queryByTcUserCode(tcUserCode);
		menuNodeList = this.convertToNodeList(menuList);
		ArrayNode menuArrayNode = buildMenuV2(menuNodeList, rootTcRowid);
		// 返回
		return menuArrayNode;
	}
	
	/**
	 * 递归构建菜单树V2
	 * @param nodeMap
	 * @param pid
	 * @return
	 * @throws JsonProcessingException
	 */
	private ArrayNode buildMenuV2(List<ObjectNode> menuNodeList, Long pid) throws JsonProcessingException
	{
		ArrayNode menuArrayNode = restMapper.createArrayNode();
		
		if (menuNodeList == null || menuNodeList.size() == 0 || pid < 0)
			return null;
		
		for(ObjectNode menuNode : menuNodeList)
		{
			Long parentId = Long.valueOf(menuNode.get("parentId").toString());

			if (parentId.equals(pid))
			{
				menuArrayNode.addPOJO(menuNode);
				
				Long menuId = Long.valueOf(String.valueOf(menuNode.get("id")));
				
				((ArrayNode)menuNode.get("children")).addAll(buildMenuV2(menuNodeList, menuId));
			}
		}
		return menuArrayNode;
	}
	
	private List<ObjectNode> convertToNodeList(List<TbMenu0a> menuList)
	{
		List<ObjectNode> menuNodeList = menuList.stream().map(tbMenu0a ->
		{
			// init node
			ObjectNode menuNode = restMapper.createObjectNode();
			menuNode.put("path", tbMenu0a.getTcUrl2());
			menuNode.put("parentId", tbMenu0a.getTcParentRowid());
			menuNode.put("num", tbMenu0a.getTcOrder());
			menuNode.put("name", tbMenu0a.getTcName());
			menuNode.put("id", tbMenu0a.getTcRowid());
			menuNode.put("hidden", tbMenu0a.getTcShowFlag().equals("1")?false:true);
			menuNode.put("component", tbMenu0a.getTcUrl1());
			// meta
			ObjectNode metaNode = restMapper.createObjectNode();
			metaNode.put("icon", "documentation");
			metaNode.put("title", tbMenu0a.getTcName());
			menuNode.putPOJO("meta", metaNode);
			// children
			menuNode.putArray("children");
			return menuNode;
		}).collect(Collectors.toList());
		return menuNodeList;
	}
```

## PERMISSION
#### SQL:
```
SELECT T.TC_CODE
  FROM (SELECT P.TC_ROWID,
               P.TC_PARENT_ROWID,
               P.TC_CODE,
               P.TC_NAME,
               P.TC_DESCRIPTION,
               P.TC_URL1,
               P.TC_URL2,
               P.TC_LEVEL,
               P.TC_ICON_CLS,
               P.TC_SHOW_FLAG,
               P.TC_ORDER,
               ROW_NUMBER() OVER(ORDER BY P.TC_ROWID DESC) RN
          FROM TB_PERMISSION_0A P
         INNER JOIN TB_ROLE_PERMISSION_MAPPING_0A RPM
            ON P.TC_ROWID = RPM.TC_PERMISSION_ROWID
         INNER JOIN TB_ROLES_0A R
            ON RPM.TC_ROLE_ROWID = R.TC_ROWID
         INNER JOIN TB_USER_ROLE_MAPPING_0A URM
            ON R.TC_ROWID = URM.TC_ROLE_ROWID
         INNER JOIN TB_USER_INFO_0A U
            ON URM.TC_USER_INFO_ROWID = U.TC_ROWID
         WHERE 1 = 1
           AND P.TC_DESCRIPTION = '1'
         START WITH P.TC_CODE = '藏品管理系统'
        CONNECT BY PRIOR P.TC_ROWID = P.TC_PARENT_ROWID
               AND U.TC_CODE = #{tcUserCode}
         GROUP BY P.TC_ROWID,
                  P.TC_PARENT_ROWID,
                  P.TC_CODE,
                  P.TC_NAME,
                  P.TC_DESCRIPTION,
                  P.TC_URL1,
                  P.TC_URL2,
                  P.TC_LEVEL,
                  P.TC_ICON_CLS,
                  P.TC_SHOW_FLAG,
                  P.TC_ORDER) T
 ORDER BY T.RN
```
#### JAVA:
```
	/**
	 * 按用户获取权限
	 * @param tcUserCode
	 * @return
	 */
	public List<String> queryPermissionByTcUserCode(String tcUserCode)
	{
		return tbPermission0aDao.queryTcCodeByTcUserCode(tcUserCode);
	}
```