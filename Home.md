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
<summary>PostListOkController</summary>

```java
package com.cookpang.app.post;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cookpang.app.Execute;
import com.cookpang.app.post.dao.PostDAO;
import com.cookpang.app.post.read.vo.PostReadVO;
import com.google.gson.Gson;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;

public class PostListOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		
		HttpSession session = req.getSession();
		
		int userNumber = 1;
		PostDAO postDAO = new PostDAO();
		int total = postDAO.getTotal();
		//처음 게시판 페이지에 진입하면 페이지에 대한 정보가 없다
		//그러므로 temp에는 null이 들어가게 된다.
		String temp = req.getParameter("page");
		
		//null인 경우는 게시판에 처음 이동하는 것이므로 1페이지를 띄워주면 된다.
		int page = temp == null ? 1 : Integer.valueOf(temp);
		
		//한 페이지에 몇 개의 게시물? 10개
		int rowCount = 9;
		//페이지 버튼 세트는? 5개식
		int pageCount = 5;
		
		/*
		 * 0,10 -> 1페이지 
		 * 10,10 -> 2페이지 
		 * 20,10 -> 3페이지
		 */
		int startRow = (page-1)*rowCount;
		
//		Math.ceil() 올림처리
		int endPage = (int)(Math.ceil(page/(double)pageCount)*pageCount);
//		endPage는 페이지 세트 당 마지막 번호를 의미한다.
		
		int startPage = endPage-(pageCount-1);
//		startPage는 페이지 세트 당 첫 번째 번호를 의미한다.
		
		int realEndPage = (int)Math.ceil(total/(double)rowCount); //total : 게시글의 총 갯수
//		realEndPage는 전체 페이지 중 가장 마지막 번호를 의미한다.		
		
		endPage = endPage > realEndPage? realEndPage : endPage;
//		첫 번째 페이지 세트가 1~5
//		두 번째 페이지 세트가 6~10 이어도
//		realEndPage가 7이라면 두 번째 페이지 세트의 마지막 번호는 7이어야 한다.
		
		boolean prev = startPage>1;
		boolean next = endPage != realEndPage;
		
			
		Map<String, Integer>pageMap = new HashMap();
		
		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		pageMap.put("userNumber", userNumber);
		
		List <PostReadVO> posts= postDAO.selectAll(pageMap);
		
		req.setAttribute("postList", posts);
		req.setAttribute("page", page);
		req.setAttribute("startPage", startPage);
		req.setAttribute("endPage", endPage);
		req.setAttribute("prev", prev);
		req.setAttribute("next", next);
		
		// Gson 객체를 생성하고, 이를 이용해 위에 설정한 리스트를 json 형태로 변환한다.
	      Gson gson = new Gson();
	     
	     
//JsonArray 객체를 생성하고, 변수를 설정하여 할당한다. 
	      JsonArray snsList = new JsonArray();
	      
	    
/*//DAO객체를 생성할 때 만든 리스트를 stream() 메소드를 이용해 순차적으로 처리하고,
각 요소를 gson::toJson() 메소드를 이용해 JSON형태로 변환한 후
JsonParser::parseString() 메소드를 이용해 JsonElement 형태로 파싱합니다.
마지막으로 JsonArray의 변수에 각 JsonElement를 add()메소드를 통해 추가한다.	*/      
	      posts.stream()
	      .map(gson::toJson)
	      .map(JsonParser::parseString)
	      .forEach(snsList::add);
	      
	     
/*//JsonObject 객체를 생성하고 이를 이용해 JSON 형태의 결과값을 저장한다
result라는 객체에는 list, startPage, endPage, page , realEndPage라는 key와 그에 해당하는 값들이 저장된다.*/
	      JsonObject result = new JsonObject();
	      
	      result.add("list", JsonParser.parseString(snsList.toString()));
	      
	      result.addProperty("startPage", startPage);
	      result.addProperty("endPage", endPage);
	      result.addProperty("page", page);
	      result.addProperty("realEndPage", realEndPage);
	      
	      
	      
	      resp.setContentType("application/json; charSet=utf-8");
	
/*//PrintWriter 객체를 생성하고, result 객체를 문자열로 변환한 후
print()메소드를 통해 결과값을 출력한다. 마지막으로 close()메소드를 통해 출력 스트림을 닫습니다.  */    
	      PrintWriter out = resp.getWriter();
	      out.print(result.toString());
	      out.close();
	      
		
		

	
		
		
//		req.getRequestDispatcher("/app/mypage.jsp").forward(req, resp);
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

<details>
<summary>postWrite.js</summary>

```javascript
/**
 * 
 */

// 카테고리 선택시(체크박스) 스타일변경으로 표시
$(document).ready(function() {
	$('.category').on('click', function() {
		if ($(this).is(':checked')) {
			$(this)
				.closest('.category-list')
				.css('background-color', 'rgb(255 143 0 / 57%)');
			$(this)
				.closest('.category-list')
				.css('color', 'white');
				$(this)
				.closest('.category-list')
				.css('border', '0.2px solid white');
		} else {
			$(this)
				.closest('.category-list')
				.css('background-color', 'transparent');
			$(this)
				.closest('.category-list')
				.css('color', 'rgba(145, 88, 40, 0.79)');
				$(this)
				.closest('.category-list')
				.css('border', '0.2px solid #acacac66');
		}
	});
});


let $tmpInput = $('#file-input');

//사진 미리보기 추가

let $fileList = $('.preview-list');
let $cnt = $('.cnt');

console.log($tmpInput);

$tmpInput.on('change', function() {

	$('.image-upload-wrap').css("display", "none");
	$('.image-preview-wrap').css("display", "flex");

	
	let files = this.files;
	console.log(files);

	splitFile(files);
	
	//파일을 변경하면 원래 선택된 파일은 미리보기를 제거한다.
	$fileList.html('');


	for (let i = 0; i < files.length; i++) {
		let src = URL.createObjectURL(files[i]);
		//console.log('ddddddd');
		//console.log(src);

		$fileList.append(`
			<li>
				<img src="${src}" alt="미리보기 이미지" class="preview-image">
					<div class="btn-box">
						<button type='button' class='img-cancel-btn' data-name='${files[i].name}'>
							X
						</button>
					</div>
			</li>

		`);
	}
	length = $('.preview-image').length;
	checkEnd();
	
});

// 파일 분리해서 넣기



function splitFile(files) {
	
	console.log("=====================");
	console.log(files);
	let $input = $('.input');

	for (let i = 0; i < 10; i++) {
		if (i >= files.length) {
			let dt = new DataTransfer();

			$input[i].files = dt.files;
		} else {
			let dt = new DataTransfer();
			dt.items.add(files[i]);

			$input[i].files = dt.files;
		}

		console.log($input[i].files);
	}
};

// 삭제 버튼
$('.preview-list').on('click', ".img-cancel-btn", function() {
		let files = $tmpInput[0].files
		console.log("삭제!");

		$(this).parent().parent().remove();

		let fileName = $(this).data('name');
		let dt = new DataTransfer();


		for (let i = 0; i < files.length; i++) {
			if (files[i].name !== fileName) {
				dt.items.add(files[i]);
			}
		}

		files = dt.files;
		$tmpInput[0].files = files;
		
		length = $('.preview-image').length;
		
		if(idx != 0){
			idx--;
		}
		
		if(length == 0){
			$('.image-upload-wrap').css("display", "flex");
			$('.image-preview-wrap').css("display", "none");
		}
		
		if(idx == length-1){
			$previewList.css('left', -width * idx).css('transition', 'none');
		}
		console.log(`idx : ${idx}`)
		console.log(`length : ${length}`)
		checkEnd();
		splitFile(files);
	});





let $previewList = $('.preview-list');
let width = 720;
let idx = 0;
let length = 0;

checkEnd();

$('.next-btn').on('click', function() {
	console.log('next');
	idx++;

	$previewList.css('left', -width * idx).css('transition', '0.5s');
	checkEnd();
});

$('.prev-btn').on('click', function() {
	console.log('prev');

	idx--;

	$previewList.css('left', -width * idx).css('transition', '0.5s');
	checkEnd();
});



function checkEnd() {
	
	if(idx <= 0){
		$('.prev-btn').hide();
	}else {
		$('.prev-btn').show();
	}
	
	if(idx >= length - 1){
		$('.next-btn').hide();
	}else {
		$('.next-btn').show();
	}
}


// 체크박스가 선택되어있는지 여부 확인 메소드
function noneChecked() {
	let noneChecked = true;
	$('.category').each(function() {
		if ($(this).is(':checked')) {
			noneChecked = false;
			return false;
		}
	});

	return noneChecked;
}

//============================================
// 재료추가
$(document).ready(function() {
	function toggleMinusButtonVisibility() {
		$('.ingredient-element .element-minus').toggle(
			$('.ingredient-element').length > 1
		);
	}

	toggleMinusButtonVisibility();

	// 요소 플러스 버튼에 대한 이벤트 위임
	$('.ingredient-wrap').on('click', '.element-plus', function() {
		let ingredientElement = '<div class="ingredient-element">';
		ingredientElement += $(this).closest('.ingredient-element').html();
		ingredientElement += '</div>';

		console.log($(this))

		$(this)
			.closest('.ingredient-element')
			.after(ingredientElement);

		toggleMinusButtonVisibility();
	});

	// 재료 묶음 추가 요소 삭제 버튼에 대한 이벤트 위임
	$('.ingredient-wrap').on('click', '.element-minus', function() {
		$(this)
			.closest('.ingredient-element')
			.remove();
		toggleMinusButtonVisibility();
	});
});

//============================================
$(document).ready(function() {
	updateItemMinusVisibility();

	// 이벤트 위임을 사용하여 새로운 재료 항목 추가
	$('.item-edit-buttons').on('click', '.item-plus', function() {
		const newItem = $('.ingredient-item')
			.first()
			.clone();
		newItem
			.find('input[type="text"]')
			.val(''); // Clear input values
		$('.ingredient-items-container').append(newItem);
		updateItemMinusVisibility();
	});

	// 이벤트 위임을 사용하여 재료 항목 제거
	$('.item-edit-buttons').on('click', '.item-minus', function() {
		$('.ingredient-item')
			.last()
			.remove();
		updateItemMinusVisibility();
	});

	function updateItemMinusVisibility() {
		const itemCount = $('.ingredient-item').length;
		if (itemCount === 1) {
			$('.item-minus').hide();
		} else {
			$('.item-minus').show();
		}
	}
});

//===========================================





//===========================================

//ingredient category에 맞는 재료 뽑기
$(document).on('change', '#select', function() {
	let ingredientCategoryNumber = $(this).val();
	let target = this;

	console.log(ingredientCategoryNumber);

	$.ajax({
		url: '/post/postCategory.po',
		type: 'GET',
		data: {
			ingredientCategoryNumber: ingredientCategoryNumber
		},
		dataType: 'json',
		success: function(result) {
			console.log(result);


			let text = `<select name="ingredientNumber" id="" class="select-ingredient">
						<option value="-1" selected>선택하기</option>`;

			result.forEach(cate => {
				/*	text +=  `<select name="ingredientNumber" id="" class="select-ingredient">
							<option value="-1" selected>선택하기</option>`;*/


				text += `<option value="${cate.ingredientNumber}">
									${cate.ingredientName}
								</option>`;
			});
			text += `</select>`;


			//$('.ingredient-name-li').html(text);
			$(target).closest('ul').find('.ingredient-name-li').html(text);
		}
	});
});


//-------뒤로가기-------//

$('.cancel-btn i').on('click', function(){
   history.back();
});
```
</details>

<details>
<summary>postWrite.jsp</summary>

```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>postWrite</title>

<style>
.input {
	opacity: 0;
	position: absolute;
}
</style>

<style>
#file-input {
	position: absolute;
	margin-top: 500px;
	margin-left: 290px;
	z-index: 10;
}
</style>

<link rel="stylesheet"
	href="${pageContext.request.contextPath}/assets/css/postWrite.css">
<script src="https://kit.fontawesome.com/c6992f5b12.js"
	crossorigin="anonymous"></script>

<!--쿡팡 로고 글씨체-->
<script src="https://code.jquery.com/jquery-latest.min.js"></script>
<script
	src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
<script
	src="//t1.daumcdn.net/mapjsapi/bundle/postcode/prod/postcode.v2.js"></script>
<!--게시글 글꼴-->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link
	href="https://fonts.googleapis.com/css2?family=Nanum+Gothic&display=swap"
	rel="stylesheet">

</head>

<body>

	<div class="globar-wrap">

		<div class="write-box-globar-wrap">
			<div class="write-box-container">
				<input type="file" name="file" id="file-input"
					accept=".jpg, .jpeg, .png" class="please" multiple  />
				<form id="write-form" method="post"
					action="${pageContext.request.contextPath}/post/postWriteOk.po"
					method="post" class="write-box-form" enctype="multipart/form-data">
					<div class="wirte-box-wrap">

						<!--작성창 상단 -->
						<div class="write-box-header">

							<button class="cancel-btn" type="button">
								<!-- 뒤로가기 화살표 js로 처리-->
								<i class="fa-solid fa-arrow-left"></i>
							</button>

							<div class="write-box-header-content">
								<h3>레시피 등록</h3>
							</div>
							<div class="write-box-header-share">
								<!-- 게시물 최종 작성버튼 -->
								<!-- submit 버튼으로 변경 -->
								<button type="submit" class="share-button ">공유하기</button>
							</div>

						</div>


						<div class="write-box-content">

							<!-- 이미지 업로드칸(파일추가되면 미리보기로)-->
							<div class="image-upload-wrap">
								<label for="file-input" class="file-label">
									<div class="img-upload-section">

										<div class="image-upload-guide">



											<input type="file" name="file1" id="" class="input" /><br />
											<input type="file" name="file2" id="" class="input" /><br />
											<input type="file" name="file3" id="" class="input" /><br />
											<input type="file" name="file4" id="" class="input" /><br />
											<input type="file" name="file5" id="" class="input" /><br />
											<h1>
												<i class="fa-regular fa-image"></i>
											</h1>
											<br> <br> <br>
											<h2 class="file-input-msg">이곳을 클릭해 사진을 선택하세요</h2>
											<input type="file" name="file6" id="" class="input" /><br />
											<input type="file" name="file7" id="" class="input" /><br />
											<input type="file" name="file8" id="" class="input" /><br />
											<input type="file" name="file9" id="" class="input" /><br />
											<input type="file" name="file10" id="" class="input" /><br />


										</div>
									</div>
								</label>

							</div>


							<!-- 미리보기(파일이 추가되면 나타나기) -->
							<div class="image-preview-wrap">
								<div class="preview-img-controller-box">

									<ul class="preview-list">

										<li><img src="" alt="미리보기 이미지" class="preview-image">
											<div class="btn-box">
												<button type='button' class='img-cancel-btn'
													data-name='${files[i].name}'>X</button>
											</div></li>

									</ul>
									<div class="wirte-box-imgs-prev">
										<button type="button" class="img-prev-next-button prev-btn">
											<i class="fa-solid fa-circle-chevron-left"></i>
										</button>
									</div>
									<div class="wirte-box-imgs-next">
										<button type="button" class="img-prev-next-button next-btn">
											<i class="fa-solid fa-circle-chevron-right"></i>
										</button>
									</div>

								</div>


							</div>



							<!-- 사용자작성 게시물 부분 -->
							<div class="write-box-content-wrap">


								<!-- 사용자 프로필사진, 아이디 -->
								<div class="wirte-box-main-user-info">
									<div class="write-box-user-profile-img">
										<!-- 임시 프로필사진 -->
										<c:choose>
									<c:when test="${empty user.getUserProfileImageSystemName()}">
										<img
											src="https://www.thechooeok.com/common/img/default_profile.png"
											alt="${post.getUserProfileImageSystemName()}"
											class="profile-img">
									</c:when>
									<c:otherwise>
										<img src="${pageContext.request.contextPath}/upload/${user.getUserProfileImageSystemName()}"
											alt="${user.getUserProfileImageSystemName()}"
											class="profile-img">
									</c:otherwise>
								</c:choose>
									</div>
									<div class="write-box-user-id">

										<!-- 임시 사용자아이디 -->
										<c:out value="${user.getUserNickname()}"></c:out>
									</div>

								</div>


								<!-- 레시피 필요한 재료 -->
								<div class="write-box-main-content-wrap">
									<div class="write-box-main-content">
										<div class="content-wrap">
											레시피 제목 <input type="text" name="postTitle"
												class="content-title" placeholder="예) 쇠고기 미역국 끓이기">
										</div>
										<div class="content-wrap">
											레시피 카테고리 선택 <br> <br>


											<!-- 카테고리 체크박스 -->
											<!-- value의 #에 카테고리 번호or이름 넣기 -->
											<div class="categories-wrap">
												<ul class="categories">
													<label>
														<li class="category-list">밥요리<input type="checkbox"
															class="category" name="categorys" value="1">
													</li>
													</label>
													<label>
														<li class="category-list">국&탕<input type="checkbox"
															class="category" name="categorys" value="2">
													</li>
													</label>
													<label>
														<li class="category-list">찌개&전골<input type="checkbox"
															class="category" name="categorys" value="3">
													</li>
													</label>
													<label>
														<li class="category-list">볶음요리<input type="checkbox"
															class="category" name="categorys" value="4">
													</li>
													</label>
												</ul>
											</div>

											<div class="categories-wrap">
												<ul class="categories">
													<label>
														<li class="category-list">밑반찬<input type="checkbox"
															class="category" name="categorys" value="5">
													</li>
													</label>
													<label>
														<li class="category-list">찜&조림<input type="checkbox"
															class="category" name="categorys" value="6">
													</li>
													</label>
													<label>
														<li class="category-list">야식&술안주<input
															type="checkbox" class="category" name="categorys"
															value="7">
													</li>
													</label>
													<label>
														<li class="category-list">면요리<input type="checkbox"
															class="category" name="categorys" value="8">
													</li>
													</label>
												</ul>
											</div>
											<div class="categories-wrap">
												<ul class="categories">
													<label>
														<li class="category-list">샐러드<input type="checkbox"
															class="category" name="categorys" value="9">
													</li>
													</label>
													<label>
														<li class="category-list">김밥&초밥<input type="checkbox"
															class="category" name="categorys" value="10">
													</li>
													</label>
													<label>
														<li class="category-list">튀김<input type="checkbox"
															class="category" name="categorys" value="11">
													</li>
													</label>
													<label>
														<li class="category-list">스파게티<input type="checkbox"
															class="category" name="categorys" value="12">
													</li>
													</label>
												</ul>
											</div>
											<div class="categories-wrap">
												<ul class="categories">
													<label>
														<li class="category-list">간식&분식<input type="checkbox"
															class="category" name="categorys" value="13">
													</li>
													</label>
													<label>
														<li class="category-list">디저트<input type="checkbox"
															class="category" name="categorys" value="14">
													</li>
													</label>
													<label>
														<li class="category-list">구이<input type="checkbox"
															class="category" name="categorys" value="15">
													</li>
													</label>
													<label>
														<li class="category-list">토스트/샌드위치<input
															type="checkbox" class="category" name="categorys"
															value="16">
													</li>
													</label>
												</ul>
											</div>
										</div>

										<textarea name="postContent" id="main-msg" required=""
											placeholder="게시글을 작성해주세요"></textarea>

										<!-- 재료 부분 -->
										<div class="ingredient-wrap">
											<h4>재료</h4>
											<div class="ingredient-items-container">

												<div class="ingredient-item">
													<ul>
														<li><select name="ingredientCategoryNumber"
															id="select">
																<option value="-1" selected>선택하기</option>
																<c:forEach var="ingredientCategory"
																	items="${ingredientCategoryList}">
																	<option
																		value="${ingredientCategory.getIngredientCategoryNumber()}">
																		<c:out
																			value="${ingredientCategory.getIngredientCategoryName()}" />
																	</option>
																</c:forEach>
														</select>
															<h5 class="ingredient-guide-msg  msg1">재료추가/삭제</h5></li>

														<div class="ingredient-element">

															<li class="ingredient-name-li"><select
																name="ingredientNumber" id="" class="select-ingredient">
																	<option value="-1" selected>선택하기</option>
																	<c:forEach var="ingredient" items="${ingredientList}">
																		<option value="${ingredient.getIngredientNumber()}">
																			<c:out value="${ingredient.getIngredientName()}" />
																		</option>
																		
														
																	</c:forEach>
														
															</select></li>
															<li class="ingredient-quantity-li"><input
																type="text" name="ingredientQuantity"
																class="ingredient-quantity" placeholder="재료 양 예) 1/2개">
															</li>

															<!-- 재료 추가버튼 -->
															<div class="element-edit-buttons">
																<button type="button" class="element-plus" >
																	<i class="fa-solid fa-circle-plus"></i>
																</button>

																<button type="button" class="element-minus">
																	<i class="fa-solid fa-circle-minus"></i>
																</button>
															</div>

														</div>

													</ul>

												</div>

											</div>

											<!-- 재료 묶음추가버튼 -->
											<div class="item-edit-buttons">
												<h5 class="ingredient-guide-msg">재료 묶음 추가</h5>
												<button type="button" class="item-plus">
													<i class="fa-solid fa-circle-plus"></i>
												</button>

												<button type="button" class="item-minus">
													<i class="fa-solid fa-circle-minus"></i>
												</button>
											</div>

										</div>



										<!-- 본문 내용 -->
										<textarea name="postRecipeContent" id="content" required
											placeholder="레시피를 작성해주세요"></textarea>


									</div>
								</div>

							</div>

						</div>


					</div>

				</form>

			</div>

		</div>
	</div>


	<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
	<script src="${pageContext.request.contextPath}/assets/js/postWrite.js"></script>
	

</body>

</html>
```
</details>

### 📷 View
<details>
<summary>Image</summary>
</details>

***

### ✔️ 관리자 메인
- 고객관리 : 일반 회원 수, 기업 회원 수를 가져와 출력하고 총 합계를 구한다.  
- 오늘의 할 일 : 오늘까지 처리하지 않은 주문의 수를 가져와 출력한다. 
- 일별 매출 현황 : 총 7일의 주문, 결제, 환불 내역을 가져와 차트로 표현한다.
- 오늘 날짜를 기준으로 3일 전, 최근 7일, 30일의 매출 현황을 표로 출력한다.

### 💻 code

<details>
<summary> MyPageFrontController.java </summary>

```java
package com.cookpang.app.user.mypage;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.post.PostListOkController;

public class MypageFrontController extends HttpServlet{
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

		switch(target) {
		case "/mypage/mypageOk.my" :
			new MypageOkController().execute(req, resp);
			break;
		
		case "/mypage/mypageLikeOk.my" :
			new MyPageLikeOkController().execute(req, resp);
			break;
			
		case "/mypage/paymentListOk.my" :
			new PaymentListOkController().execute(req, resp);
			break;
			
		case "/mypage/mypageListOk.my" :
			new MyPageListOkController().execute(req, resp);
			break;
		
		
		}
	}
}
```
</details>

<details>
<summary>MyPageOkController.java</summary>

```java
package com.cookpang.app.user.mypage;

import java.io.IOException;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cookpang.app.Execute;
import com.cookpang.app.post.read.vo.PostReadVO;
import com.cookpang.app.user.dao.UserDAO;
import com.cookpang.app.user.mypage.dao.MypageDAO;
import com.cookpang.app.user.vo.UserVO;

public class MypageOkController implements Execute{
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		req.setCharacterEncoding("utf-8");
		HttpSession session = req.getSession();
		int userNumber =(int)session.getAttribute("userNumber");
	
		
		UserDAO userDAO = new UserDAO();
		MypageDAO mypageDAO= new MypageDAO();
		UserVO userVO = null;

		userVO= mypageDAO.getProfileInfo(userNumber);
		
		

		System.out.println(userVO);
		
	      
		req.setAttribute("userInfo", userVO);

		req.getRequestDispatcher("/app/mypage.jsp").forward(req, resp);
	}
}
```
</details>

<details>
<summary>MyPageLikeOkController.java</summary>

```java
package com.cookpang.app.user.mypage;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cookpang.app.Execute;
import com.cookpang.app.post.save.dao.PostSaveDAO;
import com.cookpang.app.post.save.vo.PostSaveVO;
import com.google.gson.Gson;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;

public class MyPageLikeOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

		HttpSession session = req.getSession();
		int userSaveNumber = Integer.valueOf(req.getParameter("userNumber"));		
		
		PostSaveDAO postSaveDAO = new PostSaveDAO();
		
		int total = postSaveDAO.getSavePost(userSaveNumber);
		// 처음 게시판 페이지에 진입하면 페이지에 대한 정보가 없다
		// 그러므로 temp에는 null이 들어가게 된다.
		String temp = req.getParameter("page");

		// null인 경우는 게시판에 처음 이동하는 것이므로 1페이지를 띄워주면 된다.
		int page = temp == null ? 1 : Integer.valueOf(temp);

		// 한 페이지에 몇 개의 게시물? 10개
		int rowCount = 9;
		// 페이지 버튼 세트는? 5개식
		int pageCount = 5;

		/*
		 * 0,10 -> 1페이지 10,10 -> 2페이지 20,10 -> 3페이지
		 */
		int startRow = (page - 1) * rowCount;

//		Math.ceil() 올림처리
		int endPage = (int) (Math.ceil(page / (double) pageCount) * pageCount);
//		endPage는 페이지 세트 당 마지막 번호를 의미한다.

		int startPage = endPage - (pageCount - 1);
//		startPage는 페이지 세트 당 첫 번째 번호를 의미한다.

		int realEndPage = (int) Math.ceil(total / (double) rowCount); // total : 게시글의 총 갯수
//		realEndPage는 전체 페이지 중 가장 마지막 번호를 의미한다.		

		endPage = endPage > realEndPage ? realEndPage : endPage;
//		첫 번째 페이지 세트가 1~5
//		두 번째 페이지 세트가 6~10 이어도
//		realEndPage가 7이라면 두 번째 페이지 세트의 마지막 번호는 7이어야 한다.

		boolean prev = startPage > 1;
		boolean next = endPage != realEndPage;

		
		System.out.println("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!");
		  System.out.println("total"+total); 
		  System.out.println("page"+page);
		  System.out.println("startRow"+startRow);
		  System.out.println("endPage"+endPage);
		  System.out.println("realEndPage"+realEndPage);
		 

		Map<String, Integer> pageMap = new HashMap();

		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		pageMap.put("userNumber", userSaveNumber);

		List<PostSaveVO> savePosts = postSaveDAO.getPostAll(pageMap);
		System.out.println(savePosts);

		// Gson 객체를 생성하고, 이를 이용해 위에 설정한 리스트를 json 형태로 변환한다.
		Gson gson = new Gson();
		
		
//JsonArray 객체를 생성하고, 변수를 설정하여 할당한다. 
		JsonObject saveResult = new JsonObject();

		//여기
//		JsonArray postList = new JsonArray();
		JsonArray savePostList = gson.toJsonTree(savePosts).getAsJsonArray();
		System.out.println(savePostList);
		/*
		 * //DAO객체를 생성할 때 만든 리스트를 stream() 메소드를 이용해 순차적으로 처리하고, 각 요소를 gson::toJson()
		 * 메소드를 이용해 JSON형태로 변환한 후 JsonParser::parseString() 메소드를 이용해 JsonElement 형태로
		 * 파싱합니다. 마지막으로 JsonArray의 변수에 각 JsonElement를 add()메소드를 통해 추가한다.
		 */
		System.out.println("==============");

//		posts.stream()
//		.map(gson::toJson)
//		.map(JsonParser::parseString)
//		.forEach(postList::add);

		System.out.println("123123123213213213213");

		/*
		 * //JsonObject 객체를 생성하고 이를 이용해 JSON 형태의 결과값을 저장한다 result라는 객체에는 list,
		 * startPage, endPage, page , realEndPage라는 key와 그에 해당하는 값들이 저장된다.
		 */
		//여기
//		result.add("list", JsonParser.parseString(postList.toString()));
		saveResult.add("userSavePost", savePostList);
		
		saveResult.addProperty("startPage", startPage);
		saveResult.addProperty("endPage", endPage);
		saveResult.addProperty("page", page);
		saveResult.addProperty("realEndPage", realEndPage);

		
		System.out.println("!!!*******************!!!");  
		System.out.println(saveResult);
		resp.setContentType("application/json; charSet=utf-8");

		/*
		 * //PrintWriter 객체를 생성하고, result 객체를 문자열로 변환한 후 print()메소드를 통해 결과값을 출력한다. 마지막으로
		 * close()메소드를 통해 출력 스트림을 닫습니다.
		 */
		PrintWriter out = resp.getWriter();
		out.print(saveResult.toString());
		System.out.println("==============");
		System.out.println(saveResult.toString());
		out.close();

//		req.getRequestDispatcher("/app/mypage.jsp").forward(req, resp);
	}

}
```
</details>

<details>
<summary>MyPageListOkController.java</summary>

```java
package com.cookpang.app.user.mypage;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cookpang.app.Execute;
import com.cookpang.app.post.dao.PostDAO;
import com.cookpang.app.post.read.vo.PostReadVO;
import com.google.gson.Gson;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;

public class MyPageListOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

		HttpSession session = req.getSession();
		int userNumber = Integer.valueOf(req.getParameter("userNumber"));
//		int userNumber = 1;
		PostDAO postDAO = new PostDAO();
		int total = postDAO.getUserPost(userNumber);
		// 처음 게시판 페이지에 진입하면 페이지에 대한 정보가 없다
		// 그러므로 temp에는 null이 들어가게 된다.
		String temp = req.getParameter("page");

		// null인 경우는 게시판에 처음 이동하는 것이므로 1페이지를 띄워주면 된다.
		int page = temp == null ? 1 : Integer.valueOf(temp);

		// 한 페이지에 몇 개의 게시물? 10개
		int rowCount = 9;
		// 페이지 버튼 세트는? 5개식
		int pageCount = 5;

		/*
		 * 0,10 -> 1페이지 10,10 -> 2페이지 20,10 -> 3페이지
		 */
		int startRow = (page - 1) * rowCount;

//		Math.ceil() 올림처리
		int endPage = (int) (Math.ceil(page / (double) pageCount) * pageCount);
//		endPage는 페이지 세트 당 마지막 번호를 의미한다.

		int startPage = endPage - (pageCount - 1);
//		startPage는 페이지 세트 당 첫 번째 번호를 의미한다.

		int realEndPage = (int) Math.ceil(total / (double) rowCount); // total : 게시글의 총 갯수
//		realEndPage는 전체 페이지 중 가장 마지막 번호를 의미한다.		

		endPage = endPage > realEndPage ? realEndPage : endPage;
//		첫 번째 페이지 세트가 1~5
//		두 번째 페이지 세트가 6~10 이어도
//		realEndPage가 7이라면 두 번째 페이지 세트의 마지막 번호는 7이어야 한다.

		boolean prev = startPage > 1;
		boolean next = endPage != realEndPage;

		
		System.out.println("!!!!!!!!!!!!!!!!!!11111");
		  System.out.println("total"+total); 
		  System.out.println("page"+page);
		  System.out.println("startRow"+startRow);
		  System.out.println("endPage"+endPage);
		  System.out.println("realEndPage"+realEndPage);
		 

		Map<String, Integer> pageMap = new HashMap();

		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		pageMap.put("userNumber", userNumber);

		List<PostReadVO> posts = postDAO.getPostAll(pageMap);
		System.out.println(posts);

		boolean checkPosts = posts.isEmpty();
		System.out.println("*********");
		System.out.println(checkPosts);
		System.out.println("*********");
		// Gson 객체를 생성하고, 이를 이용해 위에 설정한 리스트를 json 형태로 변환한다.
		Gson gson = new Gson();
		
		
//JsonArray 객체를 생성하고, 변수를 설정하여 할당한다. 
		JsonObject result = new JsonObject();

		//여기
//		JsonArray postList = new JsonArray();
		JsonArray postList = gson.toJsonTree(posts).getAsJsonArray();
		System.out.println(postList);
		/*
		 * //DAO객체를 생성할 때 만든 리스트를 stream() 메소드를 이용해 순차적으로 처리하고, 각 요소를 gson::toJson()
		 * 메소드를 이용해 JSON형태로 변환한 후 JsonParser::parseString() 메소드를 이용해 JsonElement 형태로
		 * 파싱합니다. 마지막으로 JsonArray의 변수에 각 JsonElement를 add()메소드를 통해 추가한다.
		 */
		System.out.println("==============");

//		posts.stream()
//		.map(gson::toJson)
//		.map(JsonParser::parseString)
//		.forEach(postList::add);

		System.out.println("=====%%%=========");

		/*
		 * //JsonObject 객체를 생성하고 이를 이용해 JSON 형태의 결과값을 저장한다 result라는 객체에는 list,
		 * startPage, endPage, page , realEndPage라는 key와 그에 해당하는 값들이 저장된다.
		 */
		//여기
//		result.add("list", JsonParser.parseString(postList.toString()));
		result.add("userPost", postList);
		
		result.addProperty("startPage", startPage);
		result.addProperty("endPage", endPage);
		result.addProperty("page", page);
		result.addProperty("realEndPage", realEndPage);
		result.addProperty("checkPosts", checkPosts);

		
		System.out.println("*******************");
		System.out.println(result);
		resp.setContentType("application/json; charSet=utf-8");

		/*
		 * //PrintWriter 객체를 생성하고, result 객체를 문자열로 변환한 후 print()메소드를 통해 결과값을 출력한다. 마지막으로
		 * close()메소드를 통해 출력 스트림을 닫습니다.
		 */
		PrintWriter out = resp.getWriter();
		out.print(result.toString());
		System.out.println("==============");
		System.out.println(result.toString());
		out.close();

//		req.getRequestDispatcher("/app/mypage.jsp").forward(req, resp);
	}

}
```
</details>

<details>
<summary>PaymentListOkController.java</summary>

```java
package com.cookpang.app.user.mypage;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cookpang.app.Execute;
import com.cookpang.app.payment.dao.PaymentDAO;
import com.cookpang.app.payment.vo.PaymentVO;
import com.google.gson.Gson;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;

public class PaymentListOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		
		
		req.getParameter("userNumber");
		HttpSession session = req.getSession();
		Integer userNumber = (Integer)session.getAttribute("userNumber");
//		int userNumber = 1;
		PaymentDAO paymentDAO = new PaymentDAO();
		int total = paymentDAO.getTotalList(userNumber);
		//처음 게시판 페이지에 진입하면 페이지에 대한 정보가 없다
		//그러므로 temp에는 null이 들어가게 된다.
		String temp = req.getParameter("page");
		
		//null인 경우는 게시판에 처음 이동하는 것이므로 1페이지를 띄워주면 된다.
		int page = temp == null ? 1 : Integer.valueOf(temp);
		
		//한 페이지에 몇 개의 게시물? 10개
		int rowCount = 7;
		//페이지 버튼 세트는? 5개식
		int pageCount = 5;
		
		/*
		 * 0,10 -> 1페이지 
		 * 10,10 -> 2페이지 
		 * 20,10 -> 3페이지
		 */
		int startRow = (page-1)*rowCount;
		
//		Math.ceil() 올림처리
		int endPage = (int)(Math.ceil(page/(double)pageCount)*pageCount);
//		endPage는 페이지 세트 당 마지막 번호를 의미한다.
		
		int startPage = endPage-(pageCount-1);
//		startPage는 페이지 세트 당 첫 번째 번호를 의미한다.
		
		int realEndPage = (int)Math.ceil(total/(double)rowCount); //total : 게시글의 총 갯수
//		realEndPage는 전체 페이지 중 가장 마지막 번호를 의미한다.		
		
		endPage = endPage > realEndPage? realEndPage : endPage;
//		첫 번째 페이지 세트가 1~5
//		두 번째 페이지 세트가 6~10 이어도
//		realEndPage가 7이라면 두 번째 페이지 세트의 마지막 번호는 7이어야 한다.
		
		boolean prev = startPage>1;
		boolean next = endPage != realEndPage;
		
		
		System.out.println("!@@@@@@@@@@@@@@@@@!");
		  System.out.println("total"+total); 
		  System.out.println("page"+page);
		  System.out.println("startRow"+startRow);
		  System.out.println("endPage"+endPage);
		  System.out.println("realEndPage"+realEndPage);
			
		Map<String, Integer>pageMap = new HashMap();
		
		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		pageMap.put("userNumber", userNumber);
		
		List <PaymentVO> payments= paymentDAO.paymentList(pageMap);
		
		System.out.println(payments);

		// Gson 객체를 생성하고, 이를 이용해 위에 설정한 리스트를 json 형태로 변환한다.
		Gson gson = new Gson();
		
		
//JsonArray 객체를 생성하고, 변수를 설정하여 할당한다. 
		JsonObject paymentResult = new JsonObject();

		//여기
//		JsonArray postList = new JsonArray();
		JsonArray paymentList = gson.toJsonTree(payments).getAsJsonArray();
		System.out.println(paymentList);
		/*
		 * //DAO객체를 생성할 때 만든 리스트를 stream() 메소드를 이용해 순차적으로 처리하고, 각 요소를 gson::toJson()
		 * 메소드를 이용해 JSON형태로 변환한 후 JsonParser::parseString() 메소드를 이용해 JsonElement 형태로
		 * 파싱합니다. 마지막으로 JsonArray의 변수에 각 JsonElement를 add()메소드를 통해 추가한다.
		 */
		System.out.println("==============");

//		posts.stream()
//		.map(gson::toJson)
//		.map(JsonParser::parseString)
//		.forEach(postList::add);

		System.out.println("=====%%%=========");

		/*
		 * //JsonObject 객체를 생성하고 이를 이용해 JSON 형태의 결과값을 저장한다 result라는 객체에는 list,
		 * startPage, endPage, page , realEndPage라는 key와 그에 해당하는 값들이 저장된다.
		 */
		//여기
//		result.add("list", JsonParser.parseString(postList.toString()));
		paymentResult.add("userPaymentList", paymentList);
		
		paymentResult.addProperty("startPage", startPage);
		paymentResult.addProperty("endPage", endPage);
		paymentResult.addProperty("page", page);
		paymentResult.addProperty("realEndPage", realEndPage);

		
		System.out.println("*******************");
		System.out.println(paymentResult);
		resp.setContentType("application/json; charSet=utf-8");

		/*
		 * //PrintWriter 객체를 생성하고, result 객체를 문자열로 변환한 후 print()메소드를 통해 결과값을 출력한다. 마지막으로
		 * close()메소드를 통해 출력 스트림을 닫습니다.
		 */
		PrintWriter out = resp.getWriter();
		out.print(paymentResult.toString());
		System.out.println("==============");
		System.out.println(paymentResult.toString());
		out.close();

//		req.getRequestDispatcher("/app/mypage.jsp").forward(req, resp);
	}

}
```
</details>

<details>
<summary>MyPageDAO.java</summary>

```java
package com.cookpang.app.user.mypage.dao;

import org.apache.ibatis.session.SqlSession;

import com.cookpang.app.user.vo.UserVO;
import com.mybatis.config.MyBatisConfig;

public class MypageDAO {
	 public SqlSession sqlSession;
	   
	   public MypageDAO() {
	      sqlSession = MyBatisConfig.getSqlSessionFactory().openSession(true);
	   }
	   
	   public UserVO getProfileInfo(int userNumber) {
			return sqlSession.selectOne("user.getProfileInfo", userNumber);	
		}
	   
	   public int getTotal() {
			return sqlSession.selectOne("post.getTotal");
		}
	   
}
```
</details>

<details>
<summary>manager.js</summary>

```javascript
// 모달 열기 함수
// 팔로워 모달창
function openModal() {
	console.log("click");
	document.getElementById("myModal").style.display = "block";
}

// 모달 닫기 함수
function closeModal() {
	document.getElementById("myModal").style.display = "none";
}

// 모달 닫기 버튼에 클릭 이벤트 추가
document.querySelector(".close").addEventListener("click", closeModal);



// 팔로잉 모달창
// 모달 열기 함수
function openModal2() {
	console.log("click");
	document.getElementById("myModal2").style.display = "block";
}

// 모달 닫기 함수
function closeModal2() {
	document.getElementById("myModal2").style.display = "none";
}

// 모달 닫기 버튼에 클릭 이벤트 추가
document.querySelector(".close2").addEventListener("click", closeModal2);



// click 이벤트(게시물)
let manageMember = document.querySelector("#post1");
console.log(manageMember);

manageMember.addEventListener("click", function() {
	console.log("click2");
	let memberMenu = document.querySelector("#bottom1");

	let isTrue = memberMenu.style.display == "block";

	hidden();
	active(this);
	if (isTrue) {
		$("#post1").show();
	} else {
		memberMenu.style.display = "block";
	}

	showPostList();
});

//======================================================
showPostList(userNumber);

function showPostList(userNumber, page) {
	$.ajax({
		url: '/mypage/mypageListOk.my',
		type: 'get',
		data: {
			userNumber: userNumber,
			page : page
		},
		dataType: 'json',
		success: function(result) {
			postListTable(result);
			paging(result)
		}
	});
}
$('.next-page1 .paging').on('click', 'a', function(e){
	e.preventDefault();
	let userNumber = $(this).data('number');
	let page = $(this).data('page');
	showPostList(userNumber, page);
});
//======================================================

function paging(result) {
	console.log("================");
	console.log(result);
	
	if(result.userPost.length == 0){
		return;
	}
	let page = '';

	


	page += `
	
						<p class="paging-btn-prev">
								<a href="" data-number=${result.userPost[0].userNumber} data-page=${result.startPage - 1}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_prev.jpg"
									alt="" class="direction"  />
								</a>
						</p>`
	for(let i = result.startPage; i<=result.endPage; i++){
		
			if(i == result.page){
				page += `<p class="paging-num">
								<a href="" data-number=${result.userPost[0].userNumber} data-page=${i} class="active">${i}</a>
							</p>`
			}else{
				page += `<p class="paging-num">
								<a href="" data-number=${result.userPost[0].userNumber} data-page=${i} >${i}</a>
							</p>`
			}
			
		
	}
			page += `	<p class="paging-btn-next">
								<a href="" data-number=${result.userPost[0].userNumber} data-page=${result.Endpage + 1}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_next.jpg"
									alt="다음으로"  />
								</a>
							</p>
							<p class="paging-btn" id="paging-last" >
								<a href="" data-number=${result.userPost[0].userNumber} data-page=${result.realEndPage}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_d_next.jpg"
									alt="마지막으로" />
								</a>
							</p>`
		
		$(".next-page1 .paging").html(page);				
						
					
		


}


function postListTable(result) {

	let text = '';

		if(result.userPost.length == 0){
			console.log("@@@@@@@@@@@@@@@");
			text+= `	<div>
									<h1 class="list-none">아직 등록된 게시글이 없습니다!</h1>
								</div>
			
			`;
			
		}
		
	for (let i = 0; i < result.userPost.length; i++) {
		if (i % 3 == 0) {
			text += `	<div class="ccc">`;
		}

		text += `
						<div class="bbb">
							<a href="/post/postReadOk.po?postNumber=${result.userPost[i].postNumber}" class="go-post"> <img
								src="/upload/${result.userPost[i].postThumbnail}"
								class="thumbnail-img" />
							</a>
						</div>
		`;

		if (i % 3 == 2) {
			text += `
				</div>
			`;
		}

	}
	$(".PostList").html(text);

}





// click 이벤트(구매내역)
let managePost = document.querySelector("#post2");

managePost.addEventListener("click", function() {
	let memberPost = document.querySelector("#bottom2");
	let isTrue = memberPost.style.display == "block";
	hidden();
	active(this);
	if (isTrue) {
		$("#post2").show();
	} else {
		memberPost.style.display = "block";
	}
	showPaymentList();
});


showPaymentList(userNumber);

 function showPaymentList(userNumber, page) {
	$.ajax({
		url: '/mypage/paymentListOk.my',
		type: 'get',
		data: {
			userNumber: userNumber,
			page : page
		},
		dataType: 'json',
		success: function(paymentResult) {
			postPaymentTable(paymentResult);
			pagingPayment(paymentResult);
		}
	});
}

$('.next-page2 .paging').on('click', 'a', function(e){
	e.preventDefault();
	let userNumber = $(this).data('number');
	let page = $(this).data('page');
	showPaymentList(userNumber, page);
});



function postPaymentTable(paymentResult){
/*console.log("^^^^^^^^^^^^^^^^^");
console.log(paymentResult);*/
	
	let pay = '';
	
	if(paymentResult.userPaymentList.length == 0){
			console.log("@@@@@@@@@@@@@@@");
			pay+= `	<div>
									<h1 class="list-none">구매 내역이 없습니다!</h1>
								</div>
			
			`
			
		}else{
	
	
	
		pay = `<div class="history-name">
                     <div class="history-number">주문번호</div>
                     <div class="history-picture">상품사진</div>
                     <div class="history-name2">상품이름</div>
                     <div class="history-date">구매날짜</div>
                     <div class="history-price">상품가격</div>
                     <div class="history-price">수량</div>
                     <div class="history-price">주문상태</div>
                  </div>`
				}

	for (let i = 0; i < paymentResult.userPaymentList.length; i++){
		 
		pay += `<div class="purchase-ok1">
                     	<div class="ok-number">${paymentResult.userPaymentList[i].orderNumber}</div>
                     	<div class="ok-picture">
                        	<a href="#"> <img
                           src="/upload/${paymentResult.userPaymentList[i].ingredientImageSystemName}"
                           alt="" class="ok-picture-img" />
                        	</a>
                     	</div>
                     	<div class="ok-name">
                        	<a href="#">${paymentResult.userPaymentList[i].ingredientName}</a>
                    	</div>
                     	<div class="ok-date">${paymentResult.userPaymentList[i].orderDate}</div>
                     	<div class="ok-price">${paymentResult.userPaymentList[i].orderItemPrice}</div>
					 	<div class="ok-amount">${paymentResult.userPaymentList[i].orderItemQuantity}</div>
                     	<div class="ok-orderStatus">${paymentResult.userPaymentList[i].orderStatus}</div>
                  	</div>`
	}
		$(".purchase-history").html(pay);
}

// 구매내역 페이징 처리

	function pagingPayment(paymentResult) {
	console.log("================");
	console.log(paymentResult);
	
	if(paymentResult.userPaymentList.length == 0){
		console.log("&*&*&*&*&*&*&&*&*");
		return;
	}
	
	let pagingPay= '';

	/*pagingPay = `<div class="paging" >`*/


	pagingPay += `
	
						<p class="paging-btn-prev">
								<a href="" data-number=${paymentResult.userPaymentList[0].userNumber} data-page=${paymentResult.startPage - 1}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_prev.jpg"
									alt="" class="direction"  />
								</a>
						</p>`
	for(let i = paymentResult.startPage; i<=paymentResult.endPage; i++){
		
			if(i == paymentResult.page){
				pagingPay += `<p class="paging-num">
								<a href="" data-number=${paymentResult.userPaymentList[0].userNumber} data-page=${i} class="active">${i}</a>
							</p>`
			}else{
				pagingPay += `<p class="paging-num">
								<a href="" data-number=${paymentResult.userPaymentList[0].userNumber} data-page=${i} >${i}</a>
							</p>`
			}
			
		
	}
			pagingPay += `	<p class="paging-btn-next">
								<a href="" data-number=${paymentResult.userPaymentList[0].userNumber} data-page=${paymentResult.Endpage + 1}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_next.jpg"
									alt="다음으로"  />
								</a>
							</p>
							<p class="paging-btn" id="paging-last" >
								<a href="" data-number=${paymentResult.userPaymentList[0].userNumber} data-page=${paymentResult.realEndPage}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_d_next.jpg"
									alt="마지막으로" />
								</a>
							</p>`
							
			/*pagingPay = `</div>`*/
		$(".next-page2 .paging").html(pagingPay);				
	    console.log("##############3");
}
	
	




// click 이벤트(찜한레시피)
let managePay = document.querySelector("#post3");
managePay.addEventListener("click", function() {
	let memberPay = document.querySelector("#bottom3");
	let isTrue = memberPay.style.display == "block";
	hidden();
	active(this);
	if (isTrue) {
		
		$("#post3").show();
	} else {
		memberPay.style.display = "block";
	}
	showLikeList();
});


// 찜한 리스트 불러오기

showLikeList(userNumber);

 function showLikeList(userNumber, page) {
	$.ajax({
		url: '/mypage/mypageLikeOk.my',
		type: 'get',
		data: {
			userNumber: userNumber,
			page : page
		},
		dataType: 'json',
		success: function(saveResult) {
			postLikeTable(saveResult);
			pagingLike(saveResult);
		}
	});
}

$('.pagingLike').on('click', 'a', function(e){
	e.preventDefault();
	let userNumber = $(this).data('number');
	let page = $(this).data('page');
	showLikeList(userNumber, page);
});

function postLikeTable(saveResult) {

	console.log(saveResult);
	let text = '';
		if(saveResult.userSavePost.length == 0){
			text+= `	<div>
									<h1 class="list-none">아직 등록된 게시글이 없습니다!</h1>
								</div>
			
			`;
		}
	for (let i = 0; i < saveResult.userSavePost.length; i++) {
		
		/*text = ``*/
		
		if (i % 3 == 0) {
			text += `	<div class="ccc">`;
		}

		text += `
						<div class="bbb">
							<a href="/post/postReadOk.po?postNumber=${saveResult.userSavePost[i].postNumber}" class="go-post"> <img
								src="/upload/${saveResult.userSavePost[i].postThumbnail}"
								class="thumbnail-img" />
							</a>
						</div>
		`;

		if (i % 3 == 2) {
			text += `
				</div>
			`;
		}

	}
	$(".LikeRecipe").html(text);

}

//찜한 리스트 페이징 처리
function pagingLike(saveResult) {
	console.log("================");
	console.log(saveResult);
	
	let likePage = '';
	
	if(saveResult.userSavePost.length == 0){
		return;
		}
	


	likePage += `
	
						<p class="paging-btn-prev">
								<a href="" data-number=${saveResult.userSavePost[0].userSaveNumber} data-page=${saveResult.page - 1}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_prev.jpg"
									alt="" class="direction"  />
								</a>
						</p>`
	for(let i = saveResult.startPage; i<=saveResult.endPage; i++){
		
		
			if(i == saveResult.page){
				likePage += `<p class="paging-num">
								<a href="" data-number=${saveResult.userSavePost[0].userSaveNumber} data-page=${i} class="active">${i}</a>
							</p>`
			}else{
				likePage += `<p class="paging-num">
								<a href="" data-number=${saveResult.userSavePost[0].userSaveNumber} data-page=${i} >${i}</a>
							</p>`
			}
			
		
	}
			likePage += `	<p class="paging-btn-next">
								<a href="" data-number=${saveResult.userSavePost[0].userSaveNumber} data-page=${saveResult.page + 1}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_next.jpg"
									alt="다음으로"  />
								</a>
							</p>
							<p class="paging-btn" id="paging-last" >
								<a href="" data-number=${saveResult.userSavePost[0].userSaveNumber} data-page=${saveResult.realEndPage}> <img
									src="https://2bob.co.kr/skin/nodskin_argio/images/paging_d_next.jpg"
									alt="마지막으로" />
								</a>
							</p>`
							
		$(".pagingLike").html(likePage);				
						
					
		


}





// 히든 주기
function hidden() {
	let $test = $(".test");
	$("#bottom1").hide();
	$test.hide();
}

// banner에 클릭 이벤트
// 클릭시 글 위에 border 생성
function active(target) {
	$("#post1").removeClass("active-banner");
	$("#post2").removeClass("active-banner");
	$("#post3").removeClass("active-banner");

	$(target).addClass("active-banner");
}

// 여기서부터
// 검색창
let $search = $(".find2");
$search.click(() => {
	console.log("click");

	$(".sub-find").toggleClass("sub-find__close");
	$(".sub-find2").removeClass("sub-find2__close");
	// $(".sub-find").stop().animate({ left: "toggle" });
});

$(function() {
	$(".left_sub_menu").hide();
	$(".has_sub").click(function() {
		$(".left_sub_menu").fadeToggle(300);
	});
	// 왼쪽메뉴 드롭다운
	$(".sub_menu ul.small_menu").hide();
	$(".sub_menu ul.big_menu").click(function() {
		$("ul", this).slideToggle(300);
	});
	// 외부 클릭 시 좌측 사이드 메뉴 숨기기
	$(".overlay").on("click", function() {
		$(".left_sub_menu").fadeOut();
		$(".hide_sidemenu").fadeIn();
	});
});

// 알림창
let $search2 = $(".alarmm");
$search2.click(() => {
	console.log("click");

	$(".sub-find2").toggleClass("sub-find2__close");
	$(".sub-find").removeClass("sub-find__close");
	// $(".sub-find").stop().animate({ left: "toggle" });
});

$(function() {
	$(".left_sub_menu").hide();
	$(".has_sub").click(function() {
		$(".left_sub_menu").fadeToggle(300);
	});
	// 왼쪽메뉴 드롭다운
	$(".sub_menu ul.small_menu").hide();
	$(".sub_menu ul.big_menu").click(function() {
		$("ul", this).slideToggle(300);
	});
	// 외부 클릭 시 좌측 사이드 메뉴 숨기기
	$(".overlay").on("click", function() {
		$(".left_sub_menu").fadeOut();
		$(".hide_sidemenu").fadeIn();
	});
});

// 여기까지

//회원 & 게시물 검색
$('.search-btn').on('click', function() {
	let searchCate = $('.drop-down').val();

	if (searchCate == 'user') {
		$.ajax({
			url: '/mainAjaxOk.m',
			type: 'get',
			data: { input: $('.find-btn').val().trim() },
			dataType: 'json',
			success: function(result) {
				console.log(result);
				addUserInformation(result);
				//$('.find-btn').val('');
			},
			error: function(a, b, c) {
				console.log(c);
			}
		});
	} else {
		findPost($('.find-btn').val().trim());
	}
});
// ================================================검색 Ajax==================================================== //

function findPost(keyword) {
	let form = document.createElement('form');
	form.setAttribute('charset', 'utf-8');
	form.setAttribute('method', 'get');
	form.setAttribute('action', '/mainSearch.m');

	var hiddenField = document.createElement("input");
	hiddenField.setAttribute("type", "hidden");
	hiddenField.setAttribute("name", "keyword");
	hiddenField.setAttribute("value", keyword);
	form.appendChild(hiddenField);
	
	document.body.appendChild(form);
	form.submit();
}





function addUserInformation(result) {
	
	
	let search = '';

	result.forEach(information => {
		if(information.userProfileImageSystemName==null){
					search += `
			<div class="search-man">
				<div class="man-left">
					<a href="#"> <img
						src="https://www.thechooeok.com/common/img/default_profile.png" alt="${information.userProfileImageSystemName}"
						class="man-img" />
					</a>
				</div>`
			
		}else{
		search += `
			<div class="search-man">
				<div class="man-left">
					<a href="#"> <img
						src="/upload/${information.userProfileImageSystemName}" alt="${information.userProfileImageSystemName}"
						class="man-img" />
					</a>
				</div>`
			}
				
		if(information.userNumber == userNumber ){
			search +=`<div class="man-right">
					<div class="man-id">
						<a href="/mypage/mypageOk.my?userNumber=${information.userNumber}"> ${information.userNickName} </a>
						
					</div>
					<div class="man-name">
						${information.userName}
					</div>
				</div>
				
				</div>`
			
		}	else{	
			search+=`	<div class="man-right">
					<div class="man-id">
						<a href="/user/youPage.us?userNumber=${information.userNumber}"> ${information.userNickName} </a>
						
					</div>
					<div class="man-name">
						${information.userName}
					</div>
				</div>
				
				</div>`
		}
	});

	$('.recent-searches-box').html(search);
}

//회원 & 게시물 검색

// postList 페이징 처리




// myPage 팔로잉 리스트 뽑기
$('.following').on('click', function() {
	console.log(userNumber);

	$.ajax({
		url: '/follow/followingAjax.fo',
		type: 'get',
		data : { userNumber:userNumber },
		dataType: 'json',
		success: function(result) {
			console.log(result);
			addFollowingInfo(result);
		},
		error: function(xhr, status, error) {
			console.log(error);
		}
	});
});



function addFollowingInfo(result) {


	let text = '';
	console.log(result);
	result.forEach(info => {
		text += `
		<div class="following-box1">
			<!-- 팔로워 프로필 사진 -->
			 <div class="following-img">
		
			`
		if(info.userProfileImageSystemName==null){
			text+=	`
			<img
		src="https://www.thechooeok.com/common/img/default_profile.png"
				alt="${info.userProfileImageSystemName}" class="following-img2" />
				
				`
				
			}else {
				text+=	`		
					<img
				src="/upload/${info.userProfileImageSystemName}"
						alt="${info.userProfileImageSystemName}" class="following-img2" />
						
						`
			}
			
			text+=	`
			</div>		
			<!-- 팔로워 이름, 아이디 -->
			<div class="following-nickname">
					<div class="following-nickname-box">
						<a href="/mypage/mypageOk.my?userNumber=${info.userNumber}">${info.userNickName}</a>
					</div>
				<div class="following-realname-box">${info.userName}</div>
			</div>
			<!-- 팔로워 취소 버튼 -->
			<div class="following-cancel">
								
			</div>
		</div>
		`;
	});

	$('.main-following').html(text);
	console.log("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!");
}


//팔로워 유저목록 뽑기


$('.follower').on('click', function() {
	console.log(userNumber);

	$.ajax({
		url: '/follow/followerAjax.fo',
		type: 'get',
		data : { userNumber:userNumber },
		dataType: 'json',
		success: function(result) {
			console.log(result);
			addUserInfo(result);
		},
		error: function(xhr, status, error) {
			console.log(error);
		}
	});
});



function addUserInfo(result) {


	let text = '';
	console.log(result);
	result.forEach(info => {
		text += `
		<div class="follower-box1">
			<!-- 팔로워 프로필 사진 -->
			 <div class="follower-img">`
				
				if(info.userProfileImageSystemName==null){
			text+=	`
			<img
		src="https://www.thechooeok.com/common/img/default_profile.png"
				alt="${info.userProfileImageSystemName}" class="following-img2" />
				
				`
				
			}else {
				text+=	`		
					<img
				src="/upload/${info.userProfileImageSystemName}"
						alt="${info.userProfileImageSystemName}" class="following-img2" />
						
						`
			}
			
		text+=`
			</div>		
			<!-- 팔로워 이름, 아이디 -->
			<div class="follower-nickname">
					<div class="follower-nickname-box">
						<a href="/user/youPage.us?userNumber=${info.userNumber}">${info.userNickName}</a>
					</div>
				<div class="follower-realname-box">${info.userName}</div>
			</div>
			<!-- 팔로워 취소 버튼 -->
			<div class="follower-cancel">
								
			</div>
		</div>
		`;
	});

	$('.main').html(text);
}



// enter key -> find user & post
$('.find-btn').on('keyup', function(event) {
	let searchCate = $('.drop-down').val();

if (event.which === 13) {
	if (searchCate == 'user') {
		$.ajax({
			url: '/mainAjaxOk.m',
			type: 'get',
			data: { input: $('.find-btn').val().trim() },
			dataType: 'json',
			success: function(result) {
				console.log(result);
				addUserInformation(result);
				//$('.find-btn').val('');
			},
			error: function(a, b, c) {
				console.log(c);
			}
		});
	} else {
		findPost($('.find-btn').val().trim());
	}
	}
});
```
</details>

<details>
<summary>myPage.jsp</summary>

```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>mypage</title>
<link rel="stylesheet"
	href="${pageContext.request.contextPath}/assets/css/mypage.css" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
	href="https://fonts.googleapis.com/css2?family=Josefin+Slab:ital@1&display=swap"
	rel="stylesheet" />

<link rel="stylesheet"
	href="//cdn.jsdelivr.net/npm/font-applesdgothicneo@1.0/all.min.css">
<script src="https://kit.fontawesome.com/9416f63361.js"
	crossorigin="anonymous"></script>
</head>
<body>
	<div id="body-main">
		<div id="main-header"></div>
		<div id="main-body">
			<div class="body-main-page">
				<div class="main-page-tbb">
					<div class="main-top">
						<div class="profile-picture">
							<c:choose>
								<c:when test="${empty userInfo.getUserProfileImageSystemName()}">
									<div id="img-box">
										<img
											src="https://www.thechooeok.com/common/img/default_profile.png"
											class="profile-img" />
									</div>
								</c:when>
								<c:otherwise>
									<div class="img-box">
										<img alt=""
											src="/upload/${userInfo.getUserProfileImageSystemName()}"
											class="profile-img">
									</div>
								</c:otherwise>
							</c:choose>
							<div class="aaa">
								<div class="name-box">
									<div class="nickname-box">
										<div class="nickname">${userInfo.getUserNickname()}</div>
									</div>

									<div class="profile-btn">
										<a
											href="${pageContext.request.contextPath}/user/profileEdit.edit">프로필
											편집</a>
									</div>

								</div>

								<div class="follow-box">
									<div class="post-cnt">
										<div class="post">
											게시물
											<!-- 디비처리 숫자가 늘어나용>< -->
											<span class="cnt"> ${userInfo.getPostCount()}</span>
										</div>
									</div>
									<!-- 팔로워 모달창 시작-->
									<div class="follower-cnt">
										<!-- 모달 열기 버튼 -->
										<a class="follower" onclick="openModal()">팔로워 <!-- 디비처리 숫자가 늘어나용>< -->
											<span class="cnt">${userInfo.getFollowersCount()}</span>
										</a>
									</div>

									<!-- 모달 창 -->
									<div id="myModal" class="modal">
										<div class="modal-content">
											<div class="modal-header">
												<div class="follower-name">
													<div class="follower-name2">팔로워</div>
												</div>
												<div class="close">&times;</div>
											</div>
											<div class="main">
												<div class="main-page-box">
													<div class="main-page">
														<div class="follower-box1">
															<!-- 팔로워 프로필 사진 -->
															<div class="follower-img">
																<img
																	src="https://img.danawa.com/prod_img/500000/017/350/img/13350017_1.jpg?shrink=330:*&_v=20210224095944"
																	alt="#" class="follower-img2" />
															</div>
															<!-- 팔로워 이름, 아이디 -->
															<div class="follower-nickname">
																<div class="follower-nickname-box">
																	<a href="#">devil_gu12</a>
																</div>
																<div class="follower-realname-box">짱구</div>
															</div>
															<!-- 팔로워 취소 버튼 -->
															<div class="follower-cancel"></div>
														</div>


													</div>
												</div>
											</div>
										</div>
									</div>
									<!-- 팔로워 모달창 끝 -->

									<!-- 팔로잉 모달창 시작 -->
									<div class="following-cnt">
										<a class="following" onclick="openModal2()">팔로잉 <!-- 디비처리 숫자가 늘어나용>< -->
											<span class="cnt">${userInfo.getFollowingCount()}</span>
										</a>
									</div>

									<!-- 모달 창 -->
									<div id="myModal2" class="modal2">
										<div class="modal-content2">
											<div class="modal-header2">
												<div class="following-name">
													<div class="follower-name2">팔로잉</div>
												</div>
												<div class="close2">&times;</div>
											</div>
											<div class="main-following">
												<div class="main-page-box2">
													<div class="main-page2">
														<div class="following-box1">
															<!-- 팔로워 프로필 사진 -->
															<div class="following-img">
																<img
																	src="https://img.danawa.com/prod_img/500000/017/350/img/13350017_1.jpg?shrink=330:*&_v=20210224095944"
																	alt="#" class="following-img2" />
															</div>
															<!-- 팔로워 이름, 아이디 -->
															<div class="following-nickname">
																<div class="following-nickname-box">
																	<a href="#">devil_gu12</a>
																</div>
																<div class="following-realname-box">짱구</div>
															</div>
															<!-- 팔로워 취소 버튼 -->
															<div class="following-cancel">
																<button type="button" value="#" class="cancel-button2">
																	취소</button>
															</div>
														</div>
														<div class="following-box2">
															<!-- 팔로워 프로필 사진 -->
															<div class="following-img">
																<img
																	src="http://cso-studio-kr.dn.nexoncdn.co.kr/images/01511608942513017001.vmg"
																	alt="#" class="following-img2" />
															</div>
															<!-- 팔로워 이름, 아이디 -->
															<div class="following-nickname">
																<div class="following-nickname-box">
																	<a href="#">fuck_yury11</a>
																</div>
																<div class="following-realname-box">유리</div>
															</div>
															<!-- 팔로워 취소 버튼 -->
															<div class="following-cancel">
																<button type="button" value="#" class="cancel-button2">
																	취소</button>
															</div>
														</div>
														<div class="following-box3">
															<!-- 팔로워 프로필 사진 -->
															<div class="following-img">
																<img
																	src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTyOhdZOIR5m6Pd-V9eKT3yCP7Oqa-LCqpbvA&usqp=CAU"
																	alt="#" class="following-img2" />
															</div>
															<!-- 팔로워 이름, 아이디 -->
															<div class="following-nickname">
																<div class="following-nickname-box">
																	<a href="#">stone_gu12</a>
																</div>
																<div class="following-realname-box">맹구</div>
															</div>
															<!-- 팔로워 취소 버튼 -->
															<div class="following-cancel">
																<button type="button" value="#" class="cancel-button2">
																	취소</button>
															</div>
														</div>
														<div class="following-box4">
															<!-- 팔로워 프로필 사진 -->
															<div class="following-img">
																<img
																	src="https://d2u3dcdbebyaiu.cloudfront.net/uploads/atch_img/702/55fffa22a1c20fd069f937c27d6a764e_res.jpeg"
																	alt="#" class="following-img2" />
															</div>
															<!-- 팔로워 이름, 아이디 -->
															<div class="following-nickname">
																<div class="following-nickname-box">
																	<a href="#">stainless_water13</a>
																</div>
																<div class="following-realname-box">철수</div>
															</div>
															<!-- 팔로워 취소 버튼 -->
															<div class="following-cancel">
																<button type="button" value="#" class="cancel-button2">
																	취소</button>
															</div>
														</div>
														<!-- 팔로잉할 친구가 없어서 한번더 대기 -->

													</div>
												</div>
											</div>
										</div>
									</div>
									<!-- 팔로잉 모달창 끝 -->
								</div>
								<div class="real-name">
									<div class="name">${userInfo.getUserName()}</div>
								</div>
								<div class="introduce">
									<!-- db에서 조회해야한다. -->
									<div class="introduce-txt">${userInfo.getUserSelfIntroduction()}</div>
								</div>
							</div>

						</div>
					</div>
				</div>

				<div class="main-banner">
					<div class="banner-box">
						<div id="post1" class="banner1 active-banner">
							<!-- <a href="#" class="post-thumbnail">게시물</a> -->
							<div class="post-thumbnail">게시물</div>
						</div>
						<div id="post2" class="banner2">
							<!-- <a href="#" class="post-thumbnail2">구매내역</a> -->
							<div class="post-thumbnail2">구매내역</div>
						</div>
						<div id="post3" class="banner3">
							<!-- <a href="#" class="post-thumbnail3">찜한 레시피</a> -->
							<div class="post-thumbnail3">찜한 레시피</div>
						</div>
					</div>
				</div>


				<!-- 게시글 -->
				<div id="bottom1" class="main-bottom test">
					<div class="PostList"></div>


					<div class="next-page1">
						<div class="paging"></div>
					</div>
				</div>


				<!-- 구매내역 -->
				<div id="bottom2" class="main-bottom2 test">
					<div class="purchase-history"></div>
					<!--페이지 이동 버튼 1, 2, 3... -->
					<div class="next-page2">
						<div class="paging"></div>
					</div>
				</div>
				<!-- 찜한 레시피 -->
				<div id="bottom3" class="main-bottom3 test">
					<div class="LikeRecipe"></div>

					<div class="next-page3">
						<div class="paging">
							<div class="pageLikeList">
								<div class="pagingLike"></div>
							</div>
						</div>
					</div>
				</div>

			</div>
			<!-- 여기서부터 -->
			<!-- 사이드 바 -->
			<div class="body-side-bar">
				<div class="sidebar-menu">

					<li class="sidebar-name"><a
						href="${pageContext.request.contextPath}/mainOk.m"> <img
							alt="!"
							src="${pageContext.request.contextPath}/assets/img/main/logo3.png"
							class="logo-img">
					</a></li>



					<ul class="sidebar-ul">
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-solid fa-house"></i> <a
									href="${pageContext.request.contextPath}/mainOk.m">홈</a>
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-solid fa-magnifying-glass"></i> <a href="#"
									class="find2">검색</a>
								<!-- 검색 -->
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-regular fa-heart"></i> <a href="#" class="alarmm">알림</a>
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-regular fa-square-plus"></i> <a
									href="${pageContext.request.contextPath}/post/postWrite.po">만들기</a>
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-regular fa-bookmark"></i> <a
									href="${pageContext.request.contextPath}/mypage/mypageOk.my">찜한
									레시피</a>
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">

								<i class="fa-regular fa-user"></i>
								<c:choose>
									<c:when test="${empty sessionScope.userNumber}">
										<a href="${pageContext.request.contextPath}/user/login.us">프로필</a>
									</c:when>
									<c:otherwise>
										<a
											href="${pageContext.request.contextPath}/mypage/mypageOk.my">프로필</a>
									</c:otherwise>
								</c:choose>


							</div>
						</li>
					</ul>
					<div class="btn-group">
						<li class="sidebar-login"><c:choose>
								<c:when test="${empty sessionScope.userNumber}">
									<a href="${pageContext.request.contextPath}/user/login.us">로그인</a></li>
						</c:when>
						<c:otherwise>
							<a href="${pageContext.request.contextPath}/user/logoutOk.us">로그아웃</a>
						</c:otherwise>
						</c:choose>
					</div>


				</div>
				<!-- 검색 창 -->
				<article class="sub-find">
					<div class="search-box">
						<div class="search-box2">
							<h1 class="qqq">검색</h1>
						</div>
						<div class="search-box3">
							<!-- 사이드바 드롭다운 추가 -->
							<select class="drop-down" id="drop-down" name="fruits">
								<option value="user">회원</option>
								<option value="post">게시물</option>
							</select> <input type="text" class="find-btn" id="find-btn"
								name="searchInput" placeholder="검색" />
							<button type="button" class="search-btn">검색</button>
							<!-- 사이드바 드롭다운 추가 -->
						</div>
					</div>
					<div class="recent-searches">
						<h3 class="recent-searches2">검색 항목</h3>
					</div>
					<div class="recent-searches-box"></div>
				</article>
				<!-- 검색 창 -->
				<!-- 알림 창 -->
				<article class="sub-find2">
					<div class="search-box2">
						<div class="alarm">
							<h1 class="qqq">알림</h1>
						</div>
					</div>
					<div class="alarm-box">
						<div class="new-alarm">준비중인 서비스 입니다. \</div>
					</div>
				</article>
				<!-- 알림창 -->
			</div>
		</div>

		<div id="main-footer">
			<footer>
				<div>
					<div class="footer-content">
						<h3>Cook Pang</h3>
						<p>콘텐츠의 저작권은 제공처 또는 코리아IT아카데미 에 있으며, 이를 무단 이용하는 경우 저작권법 등에 따라
							법적책임을 질 수 있습니다.</p>
					</div>
					<div class="footer-bottom">
						<p>
							copyright © <a href="#">Cookpang</a>
						</p>
						<div class="footer-menu">
							<ul class="f-menu">
								<li><a href="">Home</a></li>
								<li><a href="">About</a></li>
								<li><a href="">Contact</a></li>
								<li><a href="">Blog</a></li>
							</ul>
						</div>
					</div>
				</div>
			</footer>
		</div>
		<!-- 여기까지 -->
	</div>

	<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
	<script src="https://code.jquery.com/jquery-3.6.4.js"></script>
	<script
		src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>

	<script>
		let userNumber = "${sessionScope.userNumber}";
	</script>
	<script src="${pageContext.request.contextPath}/assets/js/mypage.js"></script>
</body>
</html>
```
</details>

### 📷 View
<details>
<summary>Image</summary>
</details>