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

### 📷 View
<details>
<summary>Image</summary>
</details>

***

