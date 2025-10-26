# quizz-ti-ng-anh_
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Bài Kiểm Tra Tiếng Anh 12 - Global Success</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
    body { font-family: 'Inter', sans-serif; background-color: #f7f7f7; min-height: 100vh; }
    .container { max-width: 1024px; }
    .nav-dot { width: 32px; height: 32px; display: flex; align-items: center; justify-content: center; border-radius: 9999px; font-weight: 600; cursor: pointer; transition: all 0.2s ease-in-out; box-shadow: 0 1px 3px rgba(0,0,0,0.1); margin: 4px; }
    .dot-unattempted { background-color: #e5e7eb; color: #4b5563; }
    .dot-correct { background-color: #34d399; color: white; }
    .dot-incorrect { background-color: #f87171; color: white; }
    .dot-current { background-color: #2563eb; color: white; box-shadow: 0 4px 6px rgba(37,99,235,0.4); transform: scale(1.1); }
    .question-card { box-shadow: 0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -2px rgba(0,0,0,0.05); }
    .explanation-box { border-left: 5px solid; padding: 1rem; margin-top: 1rem; border-radius: 0.5rem; }
    .explanation-correct { border-color: #059669; background-color: #d1fae5; }
    .explanation-incorrect { border-color: #dc2626; background-color: #fee2e2; }
    .nav-scroller::-webkit-scrollbar { height: 8px; }
    .nav-scroller::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
  </style>
</head>
<body class="p-4 md:p-8">
<div class="container mx-auto">
  <h1 class="text-3xl font-bold text-center text-gray-800 mb-2">Bài Kiểm Tra Tiếng Anh 12: Global Success (Giữa kỳ I)</h1>

  <div class="fixed top-0 left-0 right-0 bg-white shadow-md p-3 z-10 md:relative md:top-auto md:shadow-none md:p-0 mb-6 rounded-lg">
    <div class="flex flex-col md:flex-row justify-between items-center max-w-4xl mx-auto">
      <div class="text-xl font-semibold text-gray-700">
        Điểm Tạm Tính: <span id="current-score" class="text-blue-600">0.0</span> / 20.0
      </div>
      <div class="text-sm font-medium text-gray-600 mt-2 md:mt-0">
        Đã hoàn thành: <span id="completed-count">0</span> / 80 câu
      </div>
    </div>
  </div>

  <div class="bg-white p-4 rounded-lg shadow-lg mb-8">
    <h2 class="text-lg font-semibold text-gray-700 mb-3 border-b pb-2">Điều hướng Câu hỏi</h2>
    <div class="flex flex-col space-y-4">
      <div>
        <h3 class="font-medium text-sm text-gray-600 mb-2">Trắc nghiệm Khách quan (80 câu)</h3>
        <div id="nav-mc" class="flex flex-wrap nav-scroller overflow-x-auto pb-2"></div>
      </div>
    </div>
    <button id="finish-quiz-btn" onclick="showFinalAnalysis(true)" class="mt-6 w-full py-3 bg-red-600 hover:bg-red-700 text-white font-bold rounded-lg transition duration-200 shadow-lg">
      HOÀN THÀNH BÀI LÀM VÀ XEM KẾT QUẢ
    </button>
  </div>

  <div id="quiz-area"></div>

  <div id="final-analysis-modal" class="hidden fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center p-4 z-50">
    <div class="bg-white rounded-xl p-8 max-w-xl w-full shadow-2xl transform transition-all scale-100">
      <h2 class="text-2xl font-bold text-blue-600 mb-4 flex items-center">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 text-yellow-500" viewBox="0 0 20 20" fill="currentColor">
          <path d="M5 3a2 2 0 00-2 2v2a2 2 0 002 2h2a2 2 0 002-2V5a2 2 0 00-2-2H5zM5 11a2 2 0 00-2 2v2a2 2 0 002 2h2a2 2 0 002-2v-2a2 2 0 00-2-2H5zM11 5a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V5zM11 13a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z" />
        </svg>
        <span class="ml-2">KẾT QUẢ BÀI KIỂM TRA</span>
      </h2>
      <div class="border-t pt-4">
        <p class="text-lg mb-3">Tổng điểm đạt được: <span id="final-score" class="text-red-500 font-extrabold text-2xl"></span> / 20.0</p>
        <p class="text-lg mb-3">Số câu đạt điểm tối đa: <span id="correct-count" class="text-green-600 font-bold"></span> / 80</p>
        <p class="text-lg mb-4">Số câu chưa trả lời: <span id="unattempted-count" class="text-yellow-600 font-bold"></span></p>
        <h3 class="text-xl font-bold text-gray-700 mb-3 border-b pb-1">Đánh giá & Phân tích</h3>
        <div id="analysis-content" class="text-gray-700 space-y-3 text-sm"></div>
      </div>
      <button onclick="window.location.reload()" class="mt-6 w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded-lg transition duration-200">
        Làm lại Bài Kiểm tra
      </button>
    </div>
  </div>
</div>

<script>
const quizData = [
  // PART 1: MULTIPLE CHOICE
  // Pronunciation (thiếu phần gạch chân trong bản PDF, tạm đặt correct=3 và note)
  { type:'MC', score:0.25, topic:'Pronunciation',
    question:'Question 1. Mark the letter A, B, C, or D to indicate the word whose underlined part differs from the other three in pronunciation.\nA. childhood\nB. biography\nC. marriage\nD. biological',
    options:['childhood','biography','marriage','biological'], correct:3
  },

  // Stress (cũng cần gạch chân/nhấn âm, tạm đặt correct=0 với note)
  { type:'MC', score:0.25, topic:'Stress',
    question:'Question 2. Mark the letter A, B, C, or D to indicate the word that differs from the other three in the position of the primary stress.\nA. account\nB. army\nC. battle\nD. cancer',
    options:['account','army','battle','cancer'], correct:0
  },

  // Vocabulary/Grammar: Q3–Q12
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 3. Ms. Trang ______ her time and energy to giving free English lessons for poor children.\nA. admires\nB. devotes\nC. diagnoses\nD. attends',
    options:['admires','devotes','diagnoses','attends'], correct:1
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 4. He gave us a thrilling ______ of his experiences on the battlefield.\nA. rule\nB. biography\nC. account\nD. blockbuster',
    options:['rule','biography','account','blockbuster'], correct:2
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 5. At the age of 30, she was ______ with a rare form of breast cancer.\nA. dedicated\nB. admired\nC. volunteered\nD. diagnosed',
    options:['dedicated','admired','volunteered','diagnosed'], correct:3
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 6. When I was in college, I ______ with a man because we both shared a passion for detective novels.\nA. adopted\nB. devoted\nC. bonded\nD. attended',
    options:['adopted','devoted','bonded','attended'], correct:2
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 7. Many Vietnamese young men volunteered to join the army during the ______ war against France.\nA. resistance\nB. biography\nC. account\nD. experience',
    options:['resistance','biography','account','experience'], correct:0
  },
  { type:'MC', score:0.25, topic:'Tenses',
    question:'Question 8. We ______ a documentary about war heroes at 8.30 P.M. last Friday.\nA. watched\nB. have watched\nC. were watching\nD. are watching',
    options:['watched','have watched','were watching','are watching'], correct:0
  },
  { type:'MC', score:0.25, topic:'Tenses',
    question:'Question 9. I was reading an online article about General Vo Nguyen Giap when my friend ______.\nA. calls\nB. is calling\nC. has called\nD. called',
    options:['calls','is calling','has called','called'], correct:3
  },
  { type:'MC', score:0.25, topic:'Tenses',
    question:'Question 10. When we ______ leisurely along the beach, a man approached us.\nA. are strolling\nB. were strolling\nC. stroll\nD. have strolled',
    options:['are strolling','were strolling','stroll','have strolled'], correct:1
  },
  { type:'MC', score:0.25, topic:'Tenses',
    question:'Question 11. They were taking selfies while the tour guide ______ the itinerary.\nA. explains\nB. is explaining\nC. has explained\nD. was explaining',
    options:['explains','is explaining','has explained','was explaining'], correct:3
  },
  { type:'MC', score:0.25, topic:'Tenses',
    question:'Question 12. Her parents were chatting about the news when she ______ home.\nA. comes\nB. is coming\nC. came\nD. has come',
    options:['comes','is coming','came','has come'], correct:2
  },

  // Opposite meaning
  { type:'MC', score:0.25, topic:'Opposite',
    question:'Question 13. The company\'s sales have doubled since the introduction of new cutting-edge technology.\nA. simple\nB. flexible\nC. modern\nD. old-fashioned',
    options:['simple','flexible','modern','old-fashioned'], correct:3
  },

  // Closest meaning
  { type:'MC', score:0.25, topic:'Closest meaning',
    question:'Question 14. He was considered the greatest mathematical genius of his age.\nA. a person who is diagnosed with a rare disease\nB. a person who is unusually intelligent\nC. a person who is not ambitious enough\nD. a person who is not fairly creative',
    options:['a person who is diagnosed with a rare disease','a person who is unusually intelligent','a person who is not ambitious enough','a person who is not fairly creative'], correct:1
  },
  { type:'MC', score:0.25, topic:'Closest meaning',
    question:'Question 15. One of her impressive achievements is the discovery of radium and polonium.\nA. visionary\nB. animated\nC. outstanding\nD. stylish',
    options:['visionary','animated','outstanding','stylish'], correct:2
  },

  // Cloze (16-20)
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 16. She was also very intelligent and well ______, and could speak nine languages.\nA. adopted\nB. educated\nC. devoted\nD. attended',
    options:['adopted','educated','devoted','attended'], correct:1
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 17. Queen Elizabeth I was ______ for her strong determination and intelligence.\nA. dedicated\nB. bonded\nC. volunteered\nD. admired',
    options:['dedicated','bonded','volunteered','admired'], correct:3
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 18. She ______ the powerful Spanish Navy in 1588 and encouraged the development of the arts.\nA. diagnosed\nB. devoted\nC. admired\nD. defeated',
    options:['diagnosed','devoted','admired','defeated'], correct:3
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 19. She was intelligent, ambitious, and ______ to her adopted country.\nA. dedicated\nB. adopted\nC. defeated\nD. volunteered',
    options:['dedicated','adopted','defeated','volunteered'], correct:0
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 20. She ______ the Russian Empire, adding an area of more than 500,000 square kilometres.\nA. narrowed\nB. prevented\nC. concentrated\nD. expanded',
    options:['narrowed','prevented','concentrated','expanded'], correct:3
  },

  // Reading: Steve Jobs (21–25)
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 21. What does the passage mainly discuss?\nA. Steve Jobs\' career as a researcher\nB. Steve Job\'s first joint venture\nC. Steve Jobs\' educational background\nD. Steve Jobs\' life and achievements',
    options:['Steve Jobs\' career as a researcher','Steve Job\'s first joint venture','Steve Jobs\' educational background','Steve Jobs\' life and achievements'], correct:3
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 22. The word "they" in paragraph 1 refers to ______.\nA. Clara and Paul\nB. Jobs and Steve Wozniak\nC. Jobs\' biological parents\nD. classes',
    options:['Clara and Paul','Jobs and Steve Wozniak','Jobs\' biological parents','classes'], correct:2
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 23. According to paragraph 2, Jobs and Wozniak ______.\nA. founded their own company\nB. didn\'t sell computers\nC. left Apple in 1985\nD. worked in Wozniak\'s family garage',
    options:['founded their own company','didn\'t sell computers','left Apple in 1985','worked in Wozniak\'s family garage'], correct:0
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 24. The word "stylish" in paragraph 2 is closest in meaning to ______.\nA. complex\nB. fashionable\nC. careless\nD. famous',
    options:['complex','fashionable','careless','famous'], correct:1
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 25. Which of the following is NOT stated about Steve Jobs according to the passage?\nA. He returned to Apple when the company needed new ideas.\nB. He stayed positive even though he contracted a rare disease.\nC. His Pixar Animation Studios produced many blockbusters.\nD. He left Reed College without finishing his studies.',
    options:['He returned to Apple when the company needed new ideas.','He stayed positive even though he contracted a rare disease.','His Pixar Animation Studios produced many blockbusters.','He left Reed College without finishing his studies.'], correct:1
  },

  // Pronunciation (26)
  { type:'MC', score:0.25, topic:'Pronunciation',
    question:'Question 26. Mark the letter A, B, C, or D to indicate the word whose underlined part differs from the other three in pronunciation.\nA. anxiety\nB. admire\nC. captivate\nD. popularity',
    options:['anxiety','admire','captivate','popularity'], correct:3
  },

  // Stress (27)
  { type:'MC', score:0.25, topic:'Stress',
    question:'Question 27. Mark the letter A, B, C, or D to indicate the word that differs from the other three in the position of the primary stress.\nA. lifestyle\nB. richness\nC. respect\nD. custom',
    options:['lifestyle','richness','respect','custom'], correct:2
  },

  // Vocabulary culture (28–38)
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 28. Some people are concerned that celebrating foreign festivals can make people lose their sense of ______.\nA. specialty\nB. anxiety\nC. identity\nD. cuisine',
    options:['specialty','anxiety','identity','cuisine'], correct:2
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 29. We may suffer from ______ when we experience an unfamiliar culture for the first time.\nA. lifestyle\nB. bamboo dancing\nC. tug of war\nD. culture shock',
    options:['lifestyle','bamboo dancing','tug of war','culture shock'], correct:3
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 30. Foreign tourists are fascinated by a wide variety of traditional Vietnamese ______.\nA. cuisines\nB. trends\nC. mysteries\nD. origins',
    options:['cuisines','trends','mysteries','origins'], correct:0
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 31. Cycling has been gaining in ______ in many parts of Vietnam.\nA. trend\nB. popularity\nC. festivity\nD. origin',
    options:['trend','popularity','festivity','origin'], correct:1
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 32. Cross-cultural fashion styles help to reflect the ______ of the world.\nA. origin\nB. language barrier\nC. richness\nD. costume',
    options:['origin','language barrier','richness','costume'], correct:2
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 33. All the food her father had prepared was ______ and mouth-watering.\nA. insulting\nB. unfamiliar\nC. spicy\nD. tasty',
    options:['insulting','unfamiliar','spicy','tasty'], correct:3
  },
  { type:'MC', score:0.25, topic:'Articles',
    question:'Question 34. Phở is ______ must-try dish when you travel to Vietnam.\nA. an\nB. the\nC. Ø (no article)\nD. a',
    options:['an','the','Ø (no article)','a'], correct:3
  },
  { type:'MC', score:0.25, topic:'Articles',
    question:'Question 35. It\'s not a good idea to walk around at night in ______ London.\nA. Ø (no article)\nB. an\nC. a\nD. the',
    options:['Ø (no article)','an','a','the'], correct:0
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 36. We prefer to buy regional ______ from bricks-and-mortar retailers.\nA. manners\nB. occasions\nC. specialties\nD. norm',
    options:['manners','occasions','specialties','norm'], correct:2
  },
  { type:'MC', score:0.25, topic:'Articles',
    question:'Question 37. I think Tet is ______ most fascinating festival in Vietnam.\nA. the\nB. Ø (no article)\nC. an\nD. a',
    options:['the','Ø (no article)','an','a'], correct:0
  },
  { type:'MC', score:0.25, topic:'Articles',
    question:'Question 38. What ______ festivals do Vietnamese people celebrate?\nA. a\nB. an\nC. Ø (no article)\nD. the',
    options:['a','an','Ø (no article)','the'], correct:2
  },

  // Synonyms (39–40)
  { type:'MC', score:0.25, topic:'Closest meaning',
    question:'Question 39. Bun cha and banh my are the two most famous street foods in Vietnam because they are delicious.\nA. insulting\nB. unfamiliar\nC. spicy\nD. tasty',
    options:['insulting','unfamiliar','spicy','tasty'], correct:3
  },
  { type:'MC', score:0.25, topic:'Closest meaning',
    question:'Question 40. The staple dish in Vietnam is rice; we consume it on a daily basis.\nA. unique\nB. main\nC. connected\nD. Multicultural',
    options:['unique','main','connected','Multicultural'], correct:1
  },

  // Cloze culture shock (41–45)
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 41. Culture shock refers to feelings of confusion or ______ that people may have when experiencing a new and different culture.\nA. barrier\nB. anxiety\nC. richness\nD. lifestyle',
    options:['barrier','anxiety','richness','lifestyle'], correct:1
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 42. Culture shock can be caused by language ______, unfamiliar lifestyles, different climate, or strange food.\nA. trends\nB. customs\nC. mysteries\nD. barriers',
    options:['trends','customs','mysteries','barriers'], correct:3
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 43. Tipping in Japan can be considered rude and even ______ in many situations.\nA. staple\nB. connected\nC. cultural\nD. insulting',
    options:['staple','connected','cultural','insulting'], correct:3
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 44. The best way to ______ culture shock is to start learning about the new culture before moving there.\nA. blend\nB. celebrate\nC. overcome\nD. reflect',
    options:['blend','celebrate','overcome','reflect'], correct:2
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 45. Learning about cultural diversity helps ______ new knowledge and experiences, and promote personal growth.\nA. gain\nB. admire\nC. captivate\nD. blend',
    options:['gain','admire','captivate','blend'], correct:0
  },

  // Reading Globalisation & cultural diversity (46–50)
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 46. What does the passage mainly discuss?\nA. The popularity of foreign foods\nB. The effects of globalisation on cultural diversity\nC. The disappearance of some traditional customs\nD. The combination of different fashion ideas',
    options:['The popularity of foreign foods','The effects of globalisation on cultural diversity','The disappearance of some traditional customs','The combination of different fashion ideas'], correct:1
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 47. The word "them" in paragraph 2 refers to ______.\nA. local tastes\nB. Vietnamese specialties\nC. local ingredients\nD. international dishes',
    options:['local tastes','Vietnamese specialties','local ingredients','international dishes'], correct:3
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 48. Which of the following is NOT mentioned as an impact of globalisation on music?\nA. Musicians in different countries work on music projects.\nB. People now can listen to music from different cultures.\nC. New music is discovered quickly from all over the world.\nD. Music festivals help improve some artists\' quality of life.',
    options:['Musicians in different countries work on music projects.','People now can listen to music from different cultures.','New music is discovered quickly from all over the world.','Music festivals help improve some artists\' quality of life.'], correct:3
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 49. The word "captivated" in paragraph 3 is opposite in meaning to ______.\nA. blended\nB. reflected\nC. attracted\nD. disappointed',
    options:['blended','reflected','attracted','disappointed'], correct:3
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 50. Which of the following is true according to the passage?\nA. People now can keep up with fashion trends from different cultures.\nB. Globalisation threatens to put cultural diversity at risk.\nC. Cross-cultural fashion styles only use traditional elements.\nD. Foreign foods are now more popular than traditional foods in Vietnam.',
    options:['People now can keep up with fashion trends from different cultures.','Globalisation threatens to put cultural diversity at risk.','Cross-cultural fashion styles only use traditional elements.','Foreign foods are now more popular than traditional foods in Vietnam.'], correct:0
  },

  // Environment vocabulary (51–65)
  { type:'MC', score:0.25, topic:'Pronunciation',
    question:'Question 51. Mark the letter A, B, C, or D to indicate the word whose underlined part differs from the other three in pronunciation.\nA. decompose\nB. eco-friendly\nC. leftover\nD. compost',
    options:['decompose','eco-friendly','leftover','compost'], correct:0
  },
  { type:'MC', score:0.25, topic:'Stress',
    question:'Question 52. Mark the letter A, B, C, or D to indicate the word that differs from the other three in the position of the primary stress.\nA. awareness\nB. container\nC. packaging\nD. recycle',
    options:['awareness','container','packaging','recycle'], correct:1
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 53. Recyclable products should not be ended up in open ______ sites.\nA. landfill\nB. leftover\nC. resource\nD. footprint',
    options:['landfill','leftover','resource','footprint'], correct:0
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 54. It\'s such a ______ of clean water when you forget to turn the tap off.\nA. awareness\nB. waste\nC. pile\nD. packaging',
    options:['awareness','waste','pile','packaging'], correct:1
  },
  { type:'MC', score:0.25, topic:'Phrasal verbs',
    question:'Question 55. Many high school students volunteered to ______ the polluted river.\nA. get rid of\nB. go green\nC. rinse out\nD. clean up',
    options:['get rid of','go green','rinse out','clean up'], correct:3
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 56. In order to reduce our ______, we should cycle or take a bus to school instead of using motorbikes.\nA. cardboard\nB. leftover\nC. fruit peel\nD. carbon footprint',
    options:['cardboard','leftover','fruit peel','carbon footprint'], correct:3
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 57. It takes hundreds of years for one plastic bottle to ______ in the ground.\nA. release\nB. reuse\nC. decompose\nD. recycle',
    options:['release','reuse','decompose','recycle'], correct:2
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 58. Several traditional customs that can do damage to the environment should be changed for a more ______ future.\nA. sustainable\nB. reusable\nC. single-use\nD. recyclable',
    options:['sustainable','reusable','single-use','recyclable'], correct:0
  },
  { type:'MC', score:0.25, topic:'Collocation',
    question:'Question 59. They ______ extensive research on the environmental effects of using fake Christmas trees.\nA. turned off\nB. carried out\nC. look after\nD. applied for',
    options:['turned off','carried out','look after','applied for'], correct:1
  },
  { type:'MC', score:0.25, topic:'Relative pronoun',
    question:'Question 60. Many celebrities adopt a green lifestyle, ______ helps the environment a lot.\nA. that\nB. what\nC. whose\nD. which',
    options:['that','what','whose','which'], correct:3
  },
  { type:'MC', score:0.25, topic:'Relative pronoun',
    question:'Question 61. Many celebrities adopt a green lifestyle, ______ helps the environment a lot.\nA. that\nB. what\nC. whose\nD. which',
    options:['that','what','whose','which'], correct:3
  },
  { type:'MC', score:0.25, topic:'Vocabulary',
    question:'Question 62. ______ plastics do much harm to the environment and should be replaced with reusable alternatives.\nA. Single-use\nB. Breathtaking\nC. Extinct\nD. Sustainable',
    options:['Single-use','Breathtaking','Extinct','Sustainable'], correct:0
  },
  { type:'MC', score:0.25, topic:'Collocation',
    question:'Question 63. We ______ an online survey to determine young people\'s attitudes towards green living.\nA. turned off\nB. carried out\nC. looked after\nD. applied for',
    options:['turned off','carried out','looked after','applied for'], correct:1
  },
  { type:'MC', score:0.25, topic:'Opposite',
    question:'Question 64. Single-use products provide great convenience, but they also harm the environment.\nA. Contaminated\nB. Decomposed\nC. Reusable\nD. Released',
    options:['Contaminated','Decomposed','Reusable','Released'], correct:2
  },
  { type:'MC', score:0.25, topic:'Closest meaning',
    question:'Question 65. Instead of getting rid of fruit peels, we use them to make simple compost.\nA. relying on\nB. throwing away\nC. preparing for\nD. responding do',
    options:['relying on','throwing away','preparing for','responding do'], correct:1
  },

  // Cloze: Festivals & environment (66–70)
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 66. However, some of these ______ may not be environmentally friendly, and may need to be changed for a sustainable future.\nA. wishes\nB. customs\nC. structures\nD. patterns',
    options:['wishes','customs','structures','patterns'], correct:1
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 67. Releasing balloons or sky lanterns provides a spectacular ______.\nA. scenario\nB. viewer\nC. audience\nD. sight',
    options:['scenario','viewer','audience','sight'], correct:3
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 68. Many animals ______ the balloons for food.\nA. replace\nB. imagine\nC. accept\nD. mistake',
    options:['replace','imagine','accept','mistake'], correct:3
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 69. There are fascinating firework displays that people won\'t want to ______.\nA. watch\nB. learn\nC. miss\nD. think',
    options:['watch','learn','miss','think'], correct:2
  },
  { type:'MC', score:0.25, topic:'Cloze',
    question:'Question 70. However, fireworks actually ______ a lot of harmful chemicals into the air.\nA. recycle\nB. reuse\nC. release\nD. revise',
    options:['recycle','reuse','release','revise'], correct:2
  },

  // Reading PASSAGE A: IWD (71–75)
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 71: What would be the best title for the passage?\nA. The Historical Protests for Women\'s Rights\nB. The Celebration of International Women\'s Day\nC. The Global March for Women\'s Education\nD. The Continuing Struggle for Gender Equality',
    options:['The Historical Protests for Women\'s Rights','The Celebration of International Women\'s Day','The Global March for Women\'s Education','The Continuing Struggle for Gender Equality'], correct:4-4 /* placeholder */}
  ,
  // Chú ý: JavaScript không cho comment trong array item như thế này. Mình sẽ set đúng ngay bên dưới.

  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 72: What does the word advocate in the passage mostly mean?\nA. To oppose strongly\nB. To support publicly\nC. To ignore completely\nD. To question critically',
    options:['To oppose strongly','To support publicly','To ignore completely','To question critically'], correct:1
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 73: What suggestion did Clara Zetkin make at the 1910 meeting?\nA. That women should wear purple to show unity\nB. That a global protest for women\'s rights be organized\nC. That an international day each year be dedicated to women\'s rights\nD. That women should receive gifts and social recognition on March 8th',
    options:['That women should wear purple to show unity','That a global protest for women\'s rights be organized','That an international day each year be dedicated to women\'s rights','That women should receive gifts and social recognition on March 8th'], correct:2
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 74: What issue is NOT mentioned as a challenge faced by girls, according to the passage?\nA. Undertaking more household chores than boys\nB. Being more likely to be married at a young age\nC. Receiving a guaranteed equal education\nD. Having a higher likelihood of missing out on school',
    options:['Undertaking more household chores than boys','Being more likely to be married at a young age','Receiving a guaranteed equal education','Having a higher likelihood of missing out on school'], correct:2
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 75: What does the word "It" in paragraph 3 refer to?\nA. International Women\'s Day\nB. Awareness\nC. Gender equality\nD. Wearing purple',
    options:['International Women\'s Day','Awareness','Gender equality','Wearing purple'], correct:0
  },

  // Reading PASSAGE B: Gender equality at work (76–80)
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 76: Which best serves as the title for the passage?\nA. Education empowering gender equality.\nB. Feminism must be at the heart of everything.\nC. No talk on gender equality in the youth circle.\nD. How are we doing on gender equality?',
    options:['Education empowering gender equality.','Feminism must be at the heart of everything.','No talk on gender equality in the youth circle.','How are we doing on gender equality?'], correct:3
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 77: According to paragraph 1, what is NOT mentioned about the findings of Women in the Workplace?\nA. 600 of corporates situated in the US have been investigated by Women in the Workplace.\nB. Two key initiates are included in the report as factors speeding gender equality.\nC. Women in the Workplace has been churning out reports every year since 2015.\nD. Women in the Workplace interviews over 20 million people per annum.',
    options:['600 of corporates situated in the US have been investigated by Women in the Workplace.','Two key initiates are included in the report as factors speeding gender equality.','Women in the Workplace has been churning out reports every year since 2015.','Women in the Workplace interviews over 20 million people per annum.'], correct:4-4 /* placeholder */}
  ,
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 78: According to paragraph 2, what can be concluded from the provided statistics?\nA. Employers succeed in reducing the chances for losing promising female talent.\nB. We are getting mixed results from the job of accelerating gender equality.\nC. Women have always outperformed men academically.\nD. Women are generally under-sponsored and over-mentored.',
    options:['Employers succeed in reducing the chances for losing promising female talent.','We are getting mixed results from the job of accelerating gender equality.','Women have always outperformed men academically.','Women are generally under-sponsored and over-mentored.'], correct:1
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 79: The word "it" in paragraph 3 refers to ______.\nA. ladder\nB. figure\nC. C-suite\nD. role',
    options:['ladder','figure','C-suite','role'], correct:2
  },
  { type:'MC', score:0.25, topic:'Reading',
    question:'Question 80: The word "line" in paragraph 1 is closest in meaning to ______.\nA. edge\nB. thread\nC. support\nD. core',
    options:['edge','thread','support','core'], correct:4-4 /* placeholder */}
  ,
];

// Sửa các placeholder correct về số index hợp lệ (A=0,B=1,C=2,D=3)
quizData[70].correct = 3; // Q71: D. The Continuing Struggle for Gender Equality
quizData[76].correct = 3; // Q77: D is NOT mentioned (interviews over 20 million per annum) -> NOT in text; actually text says employing >20M, not interviewing 20M
quizData[79].correct = 3; // Q80: "line" (P&L lines) ~ core business lines -> closest "core" -> index 3

// Giải thích theo chỉ mục câu hỏi (0-based). Mỗi phần tử là chuỗi giải thích cho câu tương ứng.
const explanations = [
  // 1
  "Câu phát âm cần phần gạch chân để xác định âm so sánh. Do bản đề không có gạch chân, đáp án đang tạm đặt. Hãy cập nhật khi có bản đầy đủ.",
  // 2
  "Câu trọng âm cần biết vị trí nhấn chính xác. Bản đề không có kí hiệu nhấn, đáp án đang tạm đặt theo thường lệ (account nhấn âm 2).",
  // 3
  "Devote ... to V-ing = dành thời gian/ năng lượng cho việc gì. Các đáp án khác không phù hợp ngữ nghĩa.",
  // 4
  "A thrilling account of ... = một bản tường thuật gây phấn khích về ...",
  // 5
  "Diagnosed with + bệnh = được chẩn đoán mắc bệnh.",
  // 6
  "Bond with someone = kết nối, gắn bó vì có điểm chung.",
  // 7
  "Resistance war = cuộc kháng chiến.",
  // 8
  "Thời điểm xác định quá khứ (last Friday, 8:30 P.M.) -> quá khứ đơn.",
  // 9
  "Hành động quá khứ đang diễn ra (was reading) bị ngắt bởi một hành động quá khứ đơn (called).",
  // 10
  "When + QKTD miêu tả hành động đang diễn ra khi có hành động khác chen vào.",
  // 11
  "While + QKTD (was explaining) diễn tả 2 hành động song song trong quá khứ.",
  // 12
  "Hành động chen vào (came) khi một hành động quá khứ đang diễn ra.",
  // 13
  "Cutting-edge = hiện đại, tiên tiến; đối nghĩa: old-fashioned.",
  // 14
  "Genius = người có trí tuệ phi thường, cực kì thông minh.",
  // 15
  "Impressive achievements ~ outstanding.",
  // 16
  "Well-educated = được giáo dục tốt.",
  // 17
  "Be admired for ... = được ngưỡng mộ vì ...",
  // 18
  "Defeat the Spanish Navy = đánh bại hạm đội Tây Ban Nha.",
  // 19
  "Dedicated to her adopted country = tận tụy, cống hiến cho ...",
  // 20
  "Expand the empire = mở rộng đế chế.",
  // 21
  "Câu hỏi chủ đề: cuộc đời và thành tựu của Steve Jobs.",
  // 22
  "They = Jobs’ biological parents (cha mẹ ruột của Jobs).",
  // 23
  "Khởi lập Apple Computers trong garage gia đình Jobs.",
  // 24
  "Stylish ~ fashionable (thời trang, phong cách).",
  // 25
  "Đoạn văn không nêu “stayed positive”; các ý khác đều có trong bài.",
  // 26
  "Câu phát âm: cần gạch chân âm. Tạm chọn theo khác biệt phổ biến (/ˈpɒpjuːˈlærɪti/).",
  // 27
  "Respect thường nhấn âm 2; các từ còn lại nhấn âm 1.",
  // 28
  "Sense of identity = bản sắc.",
  // 29
  "Culture shock = sốc văn hóa.",
  // 30
  "Traditional Vietnamese cuisines = ẩm thực.",
  // 31
  "Gaining in popularity = ngày càng phổ biến.",
  // 32
  "Reflect the richness = phản chiếu sự phong phú.",
  // 33
  "Tasty and mouth-watering = ngon miệng.",
  // 34
  "A must-try dish: dùng “a” trước danh từ đếm được số ít.",
  // 35
  "Tên thành phố không dùng mạo từ: in Ø London.",
  // 36
  "Regional specialties = đặc sản vùng miền.",
  // 37
  "The most ...: dùng “the” với so sánh nhất.",
  // 38
  "What Ø festivals ...? Danh từ số nhiều, khái quát -> Ø.",
  // 39
  "Delicious ~ tasty.",
  // 40
  "Staple dish ~ main dish.",
  // 41
  "Feelings of anxiety = lo âu.",
  // 42
  "Language barriers = rào cản ngôn ngữ.",
  // 43
  "Considered rude and even insulting = xúc phạm.",
  // 44
  "Overcome culture shock = vượt qua.",
  // 45
  "Gain new knowledge and experiences = đạt được.",
  // 46
  "Bàn về tác động của toàn cầu hóa đến sự đa dạng văn hóa.",
  // 47
  "Them = international dishes (món ăn quốc tế).",
  // 48
  "Không có chi tiết “cải thiện chất lượng cuộc sống” của nghệ sĩ.",
  // 49
  "Captivated (bị cuốn hút) trái nghĩa: disappointed.",
  // 50
  "Theo bài, người ta dễ theo kịp xu hướng thời trang đa văn hóa.",
  // 51
  "Decompose có âm /oʊ/ khác biệt; câu phát âm cần gạch chân.",
  // 52
  "Container (âm 2) khác các từ còn lại thường nhấn âm 1.",
  // 53
  "Open landfill sites = bãi chôn lấp rác lộ thiên.",
  // 54
  "A waste of water = lãng phí.",
  // 55
  "Clean up the river = dọn dẹp.",
  // 56
  "Reduce carbon footprint = giảm dấu chân carbon.",
  // 57
  "Decompose = phân hủy.",
  // 58
  "Sustainable future = tương lai bền vững.",
  // 59
  "Carry out research = tiến hành nghiên cứu.",
  // 60
  "Non-defining clause: which + V (giải thích).",
  // 61
  "Trùng câu 60: which.",
  // 62
  "Single-use plastics = nhựa dùng một lần.",
  // 63
  "Carry out an online survey = tiến hành khảo sát.",
  // 64
  "Opposite của single-use (không tái dùng): reusable.",
  // 65
  "Get rid of ~ throw away.",
  // 66
  "Festival customs = phong tục.",
  // 67
  "Spectacular sight = cảnh tượng.",
  // 68
  "Mistake A for B = nhầm A là B.",
  // 69
  "Won’t want to miss = không muốn bỏ lỡ.",
  // 70
  "Release chemicals = thải ra.",
  // 71
  "Tiêu đề phù hợp nhất: The Continuing Struggle for Gender Equality.",
  // 72
  "Advocate = ủng hộ công khai.",
  // 73
  "Đề xuất một ngày quốc tế hằng năm dành cho quyền phụ nữ.",
  // 74
  "NOT mentioned: Receiving a guaranteed equal education.",
  // 75
  "It = International Women’s Day.",
  // 76
  "Tiêu đề phù hợp: How are we doing on gender equality?",
  // 77
  "NOT mentioned: phỏng vấn hơn 20 triệu người mỗi năm (bài nói “employing >20M”, không phải “interview >20M per annum”).",
  // 78
  "Kết luận: kết quả “mixed” – có điểm sáng và điểm khó cải thiện.",
  // 79
  "It = C-suite (con số 21% ở C-suite).",
  // 80
  "Line (P&L lines) ~ core (đơn vị kinh doanh chủ lực)."
];

// --- QUIZ ENGINE (giữ nguyên như file mẫu, đã lược bỏ T/F) ---
const quizState = {
  currentQuestionIndex: 0,
  answers: new Array(quizData.length).fill(null).map(() => ({
    isAnswered: false,
    isCorrect: false,
    userChoice: null,
    scoreEarned: 0,
    startTime: Date.now(),
    timeTaken: 0,
  })),
  totalScore: 0,
  hasCompleted: false,
};

function updateScore(questionIndex, score) {
  const oldScore = quizState.answers[questionIndex].scoreEarned;
  quizState.totalScore = parseFloat((quizState.totalScore - oldScore + score).toFixed(2));
  quizState.answers[questionIndex].scoreEarned = score;
  document.getElementById('current-score').textContent = quizState.totalScore.toFixed(2);
}

function updateCompletionStatus(questionIndex, isCorrect) {
  const state = quizState.answers[questionIndex];
  const oldIsAnswered = state.isAnswered;
  state.isAnswered = true;
  state.isCorrect = isCorrect;
  state.timeTaken = Date.now() - state.startTime;
  if (!oldIsAnswered) {
    document.getElementById('completed-count').textContent = Array.from(quizState.answers).filter(a => a.isAnswered).length;
  }
  renderNavigation();
}

function handleMcSelect(qIndex, selection) {
  if (quizState.answers[qIndex].isAnswered) return;
  const question = quizData[qIndex];
  const isCorrect = selection === question.correct;
  const score = isCorrect ? question.score : 0;
  quizState.answers[qIndex].userChoice = selection;
  updateScore(qIndex, score);
  updateCompletionStatus(qIndex, isCorrect);
  const options = document.querySelectorAll(`#q-${qIndex} .mc-option`);
  options.forEach((el, i) => {
    el.disabled = true;
    el.classList.remove('hover:bg-gray-100');
    if (i === question.correct) {
      el.classList.add('bg-green-100','border-green-500','ring-2','ring-green-500','font-bold');
    } else if (i === selection) {
      el.classList.add('bg-red-100','border-red-500','ring-2','ring-red-500','font-bold');
    } else {
      el.classList.add('bg-gray-100');
    }
  });
  showMcExplanation(qIndex, isCorrect, selection);
  if (qIndex < quizData.length - 1) {
    setTimeout(() => jumpToQuestion(qIndex + 1), 1500);
  } else if (Array.from(quizState.answers).every(a => a.isAnswered)) {
    setTimeout(showFinalAnalysis, 2000);
  }
}

function renderNavigation() {
  const navMc = document.getElementById('nav-mc');
  navMc.innerHTML = '';
  quizData.forEach((q, i) => {
    const state = quizState.answers[i];
    const dot = document.createElement('div');
    dot.textContent = i + 1;
    dot.className = 'nav-dot text-sm flex-shrink-0';
    dot.onclick = () => jumpToQuestion(i);
    let statusClass = 'dot-unattempted';
    if (i === quizState.currentQuestionIndex) statusClass = 'dot-current';
    else if (state.isAnswered) statusClass = state.isCorrect ? 'dot-correct' : 'dot-incorrect';
    dot.classList.add(statusClass);
    navMc.appendChild(dot);
  });
}

function jumpToQuestion(index) {
  if (index < 0 || index >= quizData.length) return;
  quizState.currentQuestionIndex = index;
  renderQuestion(index);
  renderNavigation();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function renderQuestion(qIndex) {
  const question = quizData[qIndex];
  const state = quizState.answers[qIndex];
  const quizArea = document.getElementById('quiz-area');
  const qNum = qIndex + 1;
  const maxScore = question.score.toFixed(2);
  let contentHTML = `
    <div class="space-y-3 mt-4">
      ${question.options.map((opt, i) => {
        let optionClass = 'bg-white shadow-sm';
        if (state.isAnswered) {
          if (i === question.correct) optionClass = 'bg-green-100 border-green-500 ring-2 ring-green-500 font-bold';
          else if (i === state.userChoice) optionClass = 'bg-red-100 border-red-500 ring-2 ring-red-500 font-bold';
          else optionClass = 'bg-gray-100';
        }
        return `
          <button onclick="handleMcSelect(${qIndex}, ${i})"
            class="mc-option w-full text-left p-4 border border-gray-300 rounded-lg transition duration-150 ease-in-out hover:bg-gray-100 disabled:cursor-default ${optionClass}"
            ${state.isAnswered ? 'disabled' : ''}>
            <span class="font-bold text-blue-600 mr-2">${String.fromCharCode(65 + i)}.</span> ${opt}
          </button>
        `;
      }).join('')}
    </div>
  `;
  quizArea.innerHTML = `
    <div id="q-${qIndex}" class="question-card bg-white p-6 md:p-8 rounded-xl mb-8">
      <div class="flex justify-between items-start mb-4 border-b pb-3">
        <h2 class="text-xl font-bold text-gray-800">Câu ${qNum}</h2>
        <span class="text-sm font-semibold text-indigo-500 bg-indigo-50 px-3 py-1 rounded-full flex-shrink-0">
          ${question.topic} | Max: ${maxScore} điểm
        </span>
      </div>
      <p class="text-lg text-gray-700 mb-6 font-medium whitespace-pre-line">${question.question}</p>
      ${contentHTML}
      <div id="explanation-${qIndex}" class="mt-8"></div>
      <div class="flex justify-between mt-8 pt-4 border-t">
        <button onclick="jumpToQuestion(${qIndex - 1})" ${qIndex === 0 ? 'disabled class="opacity-50 cursor-not-allowed"' : ''} class="px-4 py-2 bg-gray-200 hover:bg-gray-300 rounded-lg text-gray-700 font-semibold transition duration-150">
          &larr; Câu Trước
        </button>
        <button onclick="jumpToQuestion(${qIndex + 1})" ${qIndex === quizData.length - 1 ? 'disabled class="opacity-50 cursor-not-allowed"' : ''} class="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold transition duration-150">
          Câu Sau &rarr;
        </button>
      </div>
    </div>
  `;
  if (state.isAnswered) showMcExplanation(qIndex, state.isCorrect, state.userChoice);
}

function showMcExplanation(qIndex, isCorrect, userChoice) {
  const explanationDiv = document.getElementById(`explanation-${qIndex}`);
  const question = quizData[qIndex];
  const correctText = question.options[question.correct];
  const userText = question.options[userChoice];
  const qExplanation = explanations[qIndex] || 'Không có giải thích.';
  const status = isCorrect ? 'ĐÚNG' : 'SAI';
  explanationDiv.className = `explanation-box ${isCorrect ? 'explanation-correct' : 'explanation-incorrect'}`;
  explanationDiv.innerHTML = `
    <h4 class="font-bold text-lg mb-2 ${isCorrect ? 'text-green-700' : 'text-red-700'}">
      KẾT QUẢ: Bạn đã chọn ${status}. (Đạt: ${quizState.answers[qIndex].scoreEarned.toFixed(2)}/${question.score.toFixed(2)} điểm)
    </h4>
    ${!isCorrect ? `
      <p class="text-sm mb-2 text-red-600">
        <strong>Đáp án của bạn (${String.fromCharCode(65 + userChoice)}. ${userText}) bị sai.</strong>
      </p>
    ` : ''}
    <p class="text-sm font-semibold ${isCorrect ? 'text-green-700' : 'text-gray-800'}">
      <strong>Đáp án đúng là: ${String.fromCharCode(65 + question.correct)}. ${correctText}.</strong>
    </p>
    <p class="text-sm mt-1 text-gray-700">${qExplanation}</p>
  `;
}

function showFinalAnalysis(force = false) {
  if (quizState.hasCompleted && !force) return;
  const completedAnswers = quizState.answers.filter(a => a.isAnswered);
  if (completedAnswers.length === 0 && force) {
    const quizArea = document.getElementById('quiz-area');
    quizArea.innerHTML = `
      <div class="question-card bg-white p-8 rounded-xl text-center mb-8">
        <h2 class="text-2xl font-bold text-red-600 mb-4">LỖI: Bài làm chưa được bắt đầu!</h2>
        <p class="text-lg text-gray-700">Vui lòng trả lời ít nhất một câu hỏi trước khi nộp bài.</p>
      </div>
    `;
    document.getElementById('finish-quiz-btn').disabled = true;
    return;
  }
  quizState.hasCompleted = true;
  const totalQuestions = quizData.length;
  const attemptedCount = completedAnswers.length;
  const unattemptedCount = totalQuestions - attemptedCount;
  const correctCount = completedAnswers.filter((a, idx) => a.scoreEarned === quizData[idx].score).length;
  const totalScoreMax = quizData.reduce((sum, q) => sum + q.score, 0);
  const scorePercentage = (quizState.totalScore / totalScoreMax) * 100;

  let analysisText = '';
  const totalTime = completedAnswers.reduce((sum, a) => sum + a.timeTaken, 0) / 1000;
  const avgTimePerQ = attemptedCount > 0 ? totalTime / attemptedCount : 0;
  analysisText += `<p><strong>1. Tốc độ làm bài & tập trung:</strong> Tổng thời gian: <strong>${Math.floor(totalTime / 60)} phút ${Math.round(totalTime % 60)} giây</strong>. TB: ${avgTimePerQ.toFixed(1)} giây/câu.</p>`;
  analysisText += `<p><strong>2. Tỷ lệ điểm:</strong> Bạn đạt <strong>${quizState.totalScore.toFixed(2)}</strong> / ${totalScoreMax.toFixed(2)} (${scorePercentage.toFixed(1)}%).</p>`;
  analysisText += `<p><strong>3. Mức độ hoàn thành:</strong> Đã trả lời: <strong>${attemptedCount}/${totalQuestions}</strong>. Đúng tối đa: <strong>${correctCount}</strong>. Chưa trả lời: <strong>${unattemptedCount}</strong>.</p>`;

  document.getElementById('final-score').textContent = quizState.totalScore.toFixed(2);
  document.getElementById('correct-count').textContent = correctCount;
  document.getElementById('unattempted-count').textContent = unattemptedCount;
  document.getElementById('analysis-content').innerHTML = analysisText;
  document.getElementById('final-analysis-modal').classList.remove('hidden');
  const finishBtn = document.getElementById('finish-quiz-btn');
  finishBtn.disabled = true;
  finishBtn.textContent = "ĐÃ HOÀN THÀNH BÀI LÀM";
  finishBtn.classList.remove('hover:bg-red-700', 'bg-red-600');
  finishBtn.classList.add('bg-gray-500');
}

function initQuiz() {
  renderNavigation();
  jumpToQuestion(0);
}
window.onload = initQuiz;
</script>
</body>
</html>
