# 📌 관리자
### ✔️ 관리자 메인
- 고객관리 : 일반 회원 수, 기업 회원 수를 가져와 출력하고 총 합계를 구한다.  
- 오늘의 할 일 : 오늘까지 처리하지 않은 주문의 수를 가져와 출력한다. 
- 일별 매출 현황 : 총 7일의 주문, 결제, 환불 내역을 가져와 차트로 표현한다.
- 오늘 날짜를 기준으로 3일 전, 최근 7일, 30일의 매출 현황을 표로 출력한다.

### 💻 code

<details>
<summary> PostFrontController.java </summary>

```java
package com.cookpang.app.post;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class PostFrontController extends HttpServlet{

	@Override
	protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		doProcess(req, resp);
	}

	@Override
	protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		doProcess(req, resp);
	}
	protected void doProcess(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		String target = req.getRequestURI().substring(req.getContextPath().length());
		System.out.println(target);
		System.out.println("프론트 컨트롤러 잘 탄당!!");

		switch(target) {
		
		/*
		 * case "/post/postListOk.po": new PostListOkController().execute(req,resp);
		 * break;
		 */
		 
		case "/post/postReadOk.po":
		new PostReadOkController().execute(req, resp);
		break;
			
		case "/post/postWrite.po":		
		new PostWriteController().execute(req,resp);
		break;
		
		case "/post/postWriteOk.po":
		new PostWriteOkController().execute(req,resp);
		break;
		
		case "/post/postDeleteOk.po":
		new PostDeleteOkController().execute(req,resp);
		break;
		
		
		case "/post/postUpdate.po":
		new PostUpdateController().execute(req,resp);
		break;
		
		case "/post/postUpdateOk.po":
		new PostUpdateOkController().execute(req,resp);
		break;
		
		case "/post/postCategory.po":
			new PostCategoryController().execute(req, resp);
			break;
		
			
		}
		
		
	}

}

```
</details>

<details>
<summary>PostCategoryController.java</summary>

```java
package com.cookpang.app.post;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.ingredient.category.dao.IngredientCategoryDAO;
import com.cookpang.app.ingredient.dto.IngredientDTO;
import com.google.gson.Gson;
import com.google.gson.JsonArray;
import com.google.gson.JsonParser;

public class PostCategoryController implements Execute{
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		IngredientCategoryDAO ingredientCategoryDAO = new IngredientCategoryDAO();
		int ingredientCategoryNumber = Integer.valueOf( req.getParameter("ingredientCategoryNumber"));
		
		System.out.println(ingredientCategoryNumber);
		List<IngredientDTO> cateList = ingredientCategoryDAO.getIngredientNumbers(ingredientCategoryNumber);
		Gson gson = new Gson();
		JsonArray jsonArr = new JsonArray();
		
		for(IngredientDTO cate : cateList) {
			String jsonString = gson.toJson(cate);
			
			jsonArr.add(JsonParser.parseString(jsonString));
		}
		
		resp.setContentType("application/json; charset=utf-8");
		
		PrintWriter out = resp.getWriter();
		out.print(jsonArr.toString());
	}

}
```
</details>

<details>
<summary>PostWriteController.java</summary>

```java
package com.cookpang.app.post;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cookpang.app.Execute;
import com.cookpang.app.ingredient.category.dao.IngredientCategoryDAO;
import com.cookpang.app.ingredient.category.dto.IngredientCategoryDTO;
import com.cookpang.app.ingredient.dao.IngredientDAO;
import com.cookpang.app.ingredient.dto.IngredientDTO;
import com.cookpang.app.user.dao.UserDAO;

public class PostWriteController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		UserDAO userDAO = new UserDAO();
		IngredientDAO ingredientDAO = new IngredientDAO();
		IngredientCategoryDAO ingredientCategoryDAO = new IngredientCategoryDAO();		
		HttpSession session = req.getSession();
		IngredientDTO ingredientNumber = (IngredientDTO)session.getAttribute("ingredientNumber");
		IngredientDTO ingredientName = (IngredientDTO)session.getAttribute("ingredientName");
		IngredientCategoryDTO ingredientCategoryNumber = (IngredientCategoryDTO)session.getAttribute("ingredientCategoryNumber");
		IngredientCategoryDTO ingredientCategoryName = (IngredientCategoryDTO)session.getAttribute("ingredientCategoryName");
		Integer userNumber = (Integer)session.getAttribute("userNumber");
		String path = null;
		
		if(userNumber == null) {
			path = "/app/user/login.jsp";
		}else {
			path = "/app/post/postWrite.jsp";
			req.setAttribute("user", userDAO.getProfileInfo(userNumber));
			req.setAttribute("ingredientList", ingredientDAO.getIngredientNumber());
			req.setAttribute("ingredientCategoryList", ingredientCategoryDAO.getIngredientCategoryNumber());
			
		}
		
		req.getRequestDispatcher(path).forward(req, resp);
		
	}
	
}
```
</details>

<details>
<summary>PostWriteOkController.java</summary>

```java
package com.cookpang.app.post;

import java.io.IOException;
import java.util.Arrays;
import java.util.Enumeration;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.ingredient.category.dao.IngredientCategoryDAO;
import com.cookpang.app.ingredient.category.dto.IngredientCategoryDTO;
import com.cookpang.app.ingredient.dto.IngredientDTO;
import com.cookpang.app.post.dao.PostDAO;
import com.cookpang.app.post.dto.PostDTO;
import com.cookpang.app.post.file.dao.PostFileDAO;
import com.cookpang.app.post.file.dto.PostFileDTO;
import com.cookpang.app.recipe.category.dao.RecipeCategoryDAO;
import com.cookpang.app.recipe.category.dto.RecipeCategoryDTO;
import com.cookpang.app.recipe.ingredient.dao.RecipeIngredientDAO;
import com.cookpang.app.recipe.ingredient.dto.RecipeIngredientDTO;
import com.oreilly.servlet.MultipartRequest;
import com.oreilly.servlet.multipart.DefaultFileRenamePolicy;

public class PostWriteOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		PostDAO postDAO = new PostDAO();
		PostDTO postDTO = new PostDTO();
		PostFileDAO postFileDAO = new PostFileDAO();
		PostFileDTO postFileDTO = new PostFileDTO();
		RecipeCategoryDAO recipeCategoryDAO = new RecipeCategoryDAO();
		IngredientDTO ingredientDTO = new IngredientDTO();
		RecipeIngredientDAO recipeIngredientDAO = new RecipeIngredientDAO();
		IngredientCategoryDAO ingredientCategoryDAO = new IngredientCategoryDAO();

		int postNumber = 0;

		String uploadPath = req.getSession().getServletContext().getRealPath("/") + "upload/";
		int fileSize = 1024 * 1024 * 100; // 5MB
		System.out.println(uploadPath);
		
		MultipartRequest multipartRequest = new MultipartRequest(req, uploadPath, fileSize, "utf-8", new DefaultFileRenamePolicy());

		
		String[] ingredientNumbers = multipartRequest.getParameterValues("ingredientNumber");
		String[] ingredientQuantities = multipartRequest.getParameterValues("ingredientQuantity");

		System.out.println(Arrays.toString(ingredientNumbers));
		System.out.println(Arrays.toString(ingredientQuantities));


		postDTO.setPostTitle(multipartRequest.getParameter("postTitle"));
		postDTO.setPostContent(multipartRequest.getParameter("postContent"));
		postDTO.setPostRecipeContent(multipartRequest.getParameter("postRecipeContent"));
		postDTO.setUserNumber((Integer) req.getSession().getAttribute("userNumber"));


		postDAO.insert(postDTO);
		postNumber = postDAO.getSequence();

		System.out.println("++++++++++++++++++++++++");
		System.out.println(postNumber);
		for (int i = 0; i < ingredientNumbers.length; i++) {
			String ingredientNumber = ingredientNumbers[i];
			String ingredientQuantity = ingredientQuantities[i];

			RecipeIngredientDTO recipeIngredientDTO = new RecipeIngredientDTO();
			recipeIngredientDTO.setIngredientNumber(Integer.parseInt(ingredientNumber));
			recipeIngredientDTO.setRecipeIngredientQuantity(ingredientQuantity);
			recipeIngredientDTO.setPostNumber(postNumber);
			recipeIngredientDAO.insert(recipeIngredientDTO);
		}

		String[] recipeCategories = multipartRequest.getParameterValues("categorys");
		System.out.println(Arrays.toString(recipeCategories));

		for (int i = 0; i < recipeCategories.length; i++) {
			String recipeCategory = recipeCategories[i];
			RecipeCategoryDTO recipeCategoryDTO = new RecipeCategoryDTO();
			recipeCategoryDTO.setCategoryNumber(Integer.parseInt(recipeCategory));
			recipeCategoryDTO.setPostNumber(postNumber);
			recipeCategoryDAO.insertC(recipeCategoryDTO);
		}

//	      
		String[] ingredientCategoryNumbers = multipartRequest.getParameterValues("ingredientCategoryNumber");
		String[] ingredientCategoryNames = multipartRequest.getParameterValues("ingredientCategoryName");

		Enumeration<String> fileNames = multipartRequest.getFileNames();
//	      이터레이터의 hasNex()
		while (fileNames.hasMoreElements()) {
//        	이터레이터의 next()
			String name = fileNames.nextElement();
			
			System.out.println(name);
			
			String fileSystemName = multipartRequest.getFilesystemName(name);
			String fileOriginalName = multipartRequest.getOriginalFileName(name);

			System.out.println(fileSystemName);
			System.out.println(fileOriginalName);
			
			if (fileSystemName == null) {
				continue;
			}

			postFileDTO.setPostFileSystemName(fileSystemName);
			postFileDTO.setPostFileOriginalName(fileOriginalName);
			postFileDTO.setPostNumber(postNumber);

			if (name.equals("file1")) {
				postDTO.setPostThumbnail(fileSystemName);
			}

			System.out.println(postFileDTO);
			postFileDAO.insert(postFileDTO);
			postDAO.updateThumb(postFileDTO);
		}

		resp.sendRedirect("/mypage/mypageOk.my");

	}
}
```
</details>

<details>
<summary>PostUpdateController.java</summary>

```java
package com.cookpang.app.post;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.post.dao.PostDAO;

public class PostUpdateController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		int postNumber = Integer.valueOf(req.getParameter("postNumber"));
		PostDAO postDAO = new PostDAO();
		
		req.setAttribute("post", postDAO.select(postNumber));

		req.getRequestDispatcher("/app/post/postRead.jsp").forward(req, resp);
		
	}
	
}
```
</details>

<details>
<summary>PostUpdateOkController.java</summary>

```java
package com.cookpang.app.post;

import java.io.File;
import java.io.IOException;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.post.dao.PostDAO;
import com.cookpang.app.post.dto.PostDTO;
import com.cookpang.app.post.file.dao.PostFileDAO;
import com.cookpang.app.post.file.dto.PostFileDTO;
import com.oreilly.servlet.multipart.DefaultFileRenamePolicy;
import com.oreilly.servlet.multipart.FilePart;
import com.oreilly.servlet.multipart.MultipartParser;
import com.oreilly.servlet.multipart.ParamPart;
import com.oreilly.servlet.multipart.Part;

public class PostUpdateOkController implements Execute {

	@Override
	   public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
	      PostDAO postDAO = new PostDAO();
	      PostDTO postDTO = new PostDTO();
	      PostFileDAO postFileDAO = new PostFileDAO();
	      PostFileDTO postFileDTO = new PostFileDTO();
	      int postNumber = 0;
	      
	      System.out.println("writeOk컨트롤러 들어왔다!!!");
	      System.out.println(req.getParameter("boardTitle"));
	      
	      String uploadPath = req.getSession().getServletContext().getRealPath("/") + "upload/";
	      int fileSize = 1024 * 1024 ; //5MB
	      System.out.println(uploadPath);
	      
//	      하나의 input에 multiple 속성을 사용하여 여러 파일을 전달하는 경우 아래 코드를 사용한다.
//	      =======================================

	      MultipartParser parser = new MultipartParser(req, fileSize);
	      parser.setEncoding("utf-8");
	      
	      while(true) {
//	         MultipartParser객체는 여러 폼데이터를 part객체로 분리할 수 있다.
	         Part part = parser.readNextPart();
	         
	         if(part == null) {break; }
	         String postFileSystemName = null;
	         String postFileOriginalName = null;
	         
//	         part객체가 파일 데이터를 가진 경우
	         if(part.isFile()) {
	            FilePart filePart = (FilePart)part;
	            
	            filePart.setRenamePolicy(new DefaultFileRenamePolicy());
	            postFileOriginalName = filePart.getFileName();
	            
	            if(postFileOriginalName != null) {
//	               파일을 저장하기 위한 정보를 가진 객체를 만든다.
	               File file = new File(uploadPath, postFileOriginalName);
//	               파일을 저장한다.
	               filePart.writeTo(file);
//	               저장 후 파일 이름을 다시 뽑으면 저장될 때의 이름이 나온다.
	              postFileSystemName = filePart.getFileName();
	               
	              postFileDTO.setPostFileSystemName(postFileSystemName);
	              postFileDTO.setPostFileOriginalName(postFileOriginalName);
	              postFileDTO.setPostNumber(postNumber);
	               
	              postFileDAO.insert(postFileDTO);
	            }
	            
	         }else {
//	            part객체가 문자열 데이터를 가진 경우
	            ParamPart paramPart  = (ParamPart)part;
	            String paramName = paramPart.getName();
	            String paramValue = paramPart.getStringValue();
	            
	            if(paramName.equals("postTitle")) {
	               postDTO.setPostTitle(paramValue);
	            }else if(paramName.equals("postContent")) {
	               postDTO.setPostContent(paramValue);
	            }else if(paramName.equals("postRecipeContent")) {
	            	postDTO.setPostRecipeContent(paramValue);
	            }else if(paramName.equals("postNumber")) {
	                postNumber = Integer.parseInt(paramValue);
	                postDTO.setPostNumber(postNumber);
	             }
	            
	            if(postDTO.getPostTitle() == null || postDTO.getPostContent() == null) { continue; }
	            
	            postDTO.setUserNumber((Integer)req.getSession().getAttribute("userNumber"));
	            postDAO.update(postDTO);
	            
	            
	            List<PostFileDTO> files = postFileDAO.select(postNumber);
	            
	            files.stream().map(file -> file.getPostFileSystemName())
	            .map(name -> new File(uploadPath, name))
	            .filter(tmp -> tmp.exists())
	            .forEach(tmp -> tmp.delete());
	            
	            postFileDAO.delete(postNumber);
	            
	         }
	      } 
	      resp.sendRedirect("/post/postListOk.po");
	  
	   }
	}
```
</details>

<details>
<summary>PostDAO.java</summary>

```java
package com.cookpang.app.post.dao;

import java.util.List;
import java.util.Map;

import org.apache.ibatis.session.SqlSession;

import com.cookpang.app.post.dto.PostDTO;
import com.cookpang.app.post.file.dto.PostFileDTO;
import com.cookpang.app.post.read.vo.PostReadVO;
import com.mybatis.config.MyBatisConfig;

public class PostDAO {

	public SqlSession sqlSession;
	
	public PostDAO() {
		sqlSession = MyBatisConfig.getSqlSessionFactory().openSession(true);
	}

	public void insert(PostDTO postDTO) {
		sqlSession.insert("post.insert", postDTO);
	}
	
	public void updatePostViewCount(int postNumber) {
		sqlSession.update("post.updatePostViewCount", postNumber);
	}
	
	public void update(PostDTO postDTO) {
		sqlSession.update("post.update", postDTO);
	}

	public void updateThumb(PostFileDTO postFileDTO) {
		sqlSession.update("post.updateThumb", postFileDTO);
	}
	public List <PostReadVO> selectAll(Map<String, Integer>pageMap) {
		return sqlSession.selectList("post.postAll", pageMap);
		
	}
	
	public List <PostReadVO> getPostAll(Map<String, Integer>pageMap) {
		return sqlSession.selectList("post.getPostAll", pageMap);
		
	}
	
	public int getTotal() {
		return sqlSession.selectOne("post.getTotal");
	}


}
```
</details>


### 📷 View
<details>
<summary>Image</summary>
</details>

***