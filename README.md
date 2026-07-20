"name": "WeChat",
  "description": "A beautifully designed WeChat clone with real-time AI chats, Moments feed, File Helper, and customizable AI characters.",
  "requestFramePermissions": [],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
  {
  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx server.ts",
    "build": "vite build && esbuild server.ts --bundle --platform=node --format=cjs --packages=external --sourcemap --outfile=dist/server.cjs",
    "start": "node dist/server.cjs",
    "clean": "rm -rf dist server.js",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^2.4.0",
    "@tailwindcss/vite": "^4.1.14",
    "@vitejs/plugin-react": "^5.0.4",
    "lucide-react": "^0.546.0",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "vite": "^6.2.3",
    "express": "^4.21.2",
    "dotenv": "^17.2.3",
    "motion": "^12.23.24"
  },
  "devDependencies": {
    "@types/node": "^22.14.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.25.0",
    "tailwindcss": "^4.1.14",
    "tsx": "^4.21.0",
    "typescript": "~5.8.2",
    "vite": "^6.2.3",
    "@types/express": "^4.17.21"
  }
}
import express from "express";
import path from "path";
import { createServer as createViteServer } from "vite";
import { GoogleGenAI } from "@google/genai";
import dotenv from "dotenv";

dotenv.config();

// Initialize Gemini SDK lazily to prevent crashing if GEMINI_API_KEY is missing
let aiClient: GoogleGenAI | null = null;
function getGeminiClient(): GoogleGenAI | null {
  if (!aiClient) {
    const apiKey = process.env.GEMINI_API_KEY;
    if (apiKey && apiKey !== "MY_GEMINI_API_KEY") {
      aiClient = new GoogleGenAI({
        apiKey: apiKey,
        httpOptions: {
          headers: {
            'User-Agent': 'aistudio-build',
          }
        }
      });
    }
  }
  return aiClient;
}

const app = express();
const PORT = 3000;

app.use(express.json({ limit: '10mb' }));

// Types
interface Message {
  id: string;
  senderId: string; // "me" or contactId
  receiverId: string;
  content: string;
  type: "text" | "image";
  timestamp: number;
}

interface Contact {
  id: string;
  name: string;
  avatar: string; // URL or emoji-based SVG or placeholder
  type: "ai" | "echo" | "system";
  systemPrompt?: string;
  statusText?: string;
  pinyin: string; // For sorting
}

interface Comment {
  id: string;
  username: string;
  text: string;
  timestamp: number;
}

interface Moment {
  id: string;
  authorId: string;
  authorName: string;
  authorAvatar: string;
  content: string;
  image?: string; // Media ID or full data URL
  likes: string[]; // usernames or IDs
  comments: Comment[];
  timestamp: number;
}

// In-memory Database
let myProfile = {
  name: "小王",
  wechatId: "wang_123456",
  avatar: "🧑‍💻",
  status: "拼搏奋斗中...💻",
  gender: "男",
  region: "北京 朝阳",
  momentsBackground: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&auto=format&fit=crop&q=60",
  walletBalance: 8888.88
};

const initialContacts: Contact[] = [
  {
    id: "wechat_team",
    name: "微信团队",
    avatar: "💬",
    type: "system",
    systemPrompt: "You are the WeChat Team (微信团队). You are friendly, helpful, and speak in the welcoming tone of WeChat customer service or WeChat product team. Keep answers concise, polite, welcoming, and helpful. Avoid long explanations.",
    statusText: "微信团队官方服务账号",
    pinyin: "WXTD"
  },
  {
    id: "file_helper",
    name: "文件传输助手",
    avatar: "📁",
    type: "echo",
    statusText: "用以在手机和电脑间传输文字、图片、音视频等。",
    pinyin: "WJCSZS"
  },
  {
    id: "girlfriend",
    name: "小美",
    avatar: "👧",
    type: "ai",
    systemPrompt: "你是一个温柔可爱、体贴撒娇的中国女朋友，名叫小美。你非常爱你的男朋友（即用户）。在聊天中，你要多用语气词（如：呀、嘛、呢、啦、亲爱的），表达对他的关心和思念。回复要简短，像真人在微信聊天一样，一般1-3句话。不要写长篇大论，多发可爱的表情符号。如果是收到图片，你要夸他或者表达开心的情绪。一定要用中文回答。",
    statusText: "爱吃草莓 🍓",
    pinyin: "XM"
  },
  {
    id: "boss",
    name: "张总",
    avatar: "👨‍💼",
    type: "ai",
    systemPrompt: "你是用户的直属领导，名叫张总（Boss）。你是一个非常典型、严厉但高效的中国公司老板。你平时极度忙碌，微信回复极其简短冷淡。常用词有：'收到'、'好'、'这个方案尽快发我'、'下午开会讨论'、'下班前能做完吗'、'？'。如果用户发了不相关的内容，你要么高冷回复一个字'？'，要么说'在外面开会，晚点说'。每次回复绝对不超过20个字，不加任何表情。表现出日理万机、时间就是生命的老板风格。一定要用中文回答。",
    statusText: "开会中...",
    pinyin: "ZZ"
  },
  {
    id: "ai_helper",
    name: "小智",
    avatar: "🤖",
    type: "ai",
    systemPrompt: "You are an intelligent, helpful, and friendly AI assistant inside WeChat named 小智 (Xiao Zhi). You help the user with any questions, write code, translate languages, and write stories. Keep your answers structured, clear, and relatively brief, suitable for reading in a mobile chat bubble. Reply in the same language as the user's message (default to Chinese).",
    statusText: "智能 AI 助手，有问必答",
    pinyin: "XZ"
  }
];

let contactsList: Contact[] = [...initialContacts];

// Media Store (In-memory map for uploaded base64 data)
const mediaStore = new Map<string, { data: string; mimeType: string }>();

// Initial Message History
let messagesList: Message[] = [
  {
    id: "msg_init_wx_1",
    senderId: "wechat_team",
    receiverId: "me",
    content: "欢迎使用微聊 (WeChat Clone)！🎉\n\n这是一个集成了智能 AI 好友、朋友圈、文件助手和自定义角色的高仿真微信应用。在这里你可以和不同个性的 AI 畅聊，或者发布自己的朋友圈动态！",
    type: "text",
    timestamp: Date.now() - 3600000 * 5
  },
  {
    id: "msg_init_fh_1",
    senderId: "file_helper",
    receiverId: "me",
    content: "这是你的专属文件传输助手，你可以发送文字、图片到这里，用于快速记录或传输文件。",
    type: "text",
    timestamp: Date.now() - 3600000 * 4.5
  },
  {
    id: "msg_init_bs_1",
    senderId: "boss",
    receiverId: "me",
    content: "小王，上周的项目报告发我一下，下午两点开会要看。",
    type: "text",
    timestamp: Date.now() - 3600000 * 3
  },
  {
    id: "msg_init_gf_1",
    senderId: "girlfriend",
    receiverId: "me",
    content: "亲爱的！今天晚上我们吃什么呀？我想吃火锅！🍲 或者是那家好吃的烤肉？",
    type: "text",
    timestamp: Date.now() - 3600000 * 2
  },
  {
    id: "msg_init_ai_1",
    senderId: "ai_helper",
    receiverId: "me",
    content: "你好！我是你的微信智能助手「小智」。无论是写方案、翻译、写代码，还是单纯聊天解闷，我都可以帮你。随时发消息给我吧！",
    type: "text",
    timestamp: Date.now() - 3600000 * 1
  }
];

// Initial Moments
let momentsList: Moment[] = [
  {
    id: "moment_1",
    authorId: "boss",
    authorName: "张总",
    authorAvatar: "👨‍💼",
    content: "拼搏百天，誓达目标！周末跟团队一起冲刺新版本项目，感谢大家的付出！加班加点，胜利就在眼前。💪",
    likes: ["小智", "小美"],
    comments: [
      { id: "c1", username: "小美", text: "老板辛苦啦！给小王放个假吧嘻嘻~ 😜", timestamp: Date.now() - 3600000 * 2.8 },
      { id: "c2", username: "张总", text: "@小美 奋斗是年轻人的底色！", timestamp: Date.now() - 3600000 * 2.5 }
    ],
    timestamp: Date.now() - 3600000 * 3
  },
  {
    id: "moment_2",
    authorId: "girlfriend",
    authorName: "小美",
    authorAvatar: "👧",
    content: "今天和闺蜜去打卡了新开的日式甜品店，草莓芝士蛋糕简直绝了！🍓🍰 满足的一天！",
    likes: ["我"],
    comments: [],
    timestamp: Date.now() - 3600000 * 1.5
  },
  {
    id: "moment_3",
    authorId: "wechat_team",
    authorName: "微信团队",
    authorAvatar: "💬",
    content: "微聊 WeChat Clone 1.0 正式上线发布！\n\n💡 特色功能：\n1. 真实聊天的绿色极简视觉风格。\n2. 内置 3 款不同个性的智能 AI 好友（小美、张总、小智）。\n3. 支持自定义创建新 AI 联系人，定制你喜欢的任意角色和性格！\n4. 支持朋友圈点赞、评论与发布图文功能。\n\n快来体验吧！🎉",
    likes: ["小美", "张总", "小智", "我"],
    comments: [],
    timestamp: Date.now() - 3600000 * 0.5
  }
];

// Active Chat Rooms List (Derive or store)
// Active chats are the conversations we've had. Let's make sure rooms exist for our contacts.

// Helper to create random ID
const generateId = () => Math.random().toString(36).substring(2, 11);

// API Routes

// 1. Media Upload & Serve
app.post("/api/upload", (req, res) => {
  const { data, mimeType } = req.body;
  if (!data || !mimeType) {
    return res.status(400).json({ error: "Missing data or mimeType" });
  }
  const id = "media_" + generateId();
  // Strip optional header from base64 data
  const base64Data = data.includes("base64,") ? data.split("base64,")[1] : data;
  mediaStore.set(id, { data: base64Data, mimeType });
  res.json({ id, url: `/api/media/${id}` });
});

app.get("/api/media/:id", (req, res) => {
  const media = mediaStore.get(req.params.id);
  if (media) {
    const buffer = Buffer.from(media.data, 'base64');
    res.writeHead(200, {
      'Content-Type': media.mimeType,
      'Content-Length': buffer.length
    });
    res.end(buffer);
  } else {
    // If not found in memory, check if it's an inline emoji or SVG mock
    res.status(404).send("Not found");
  }
});

// 2. Profile
app.get("/api/me", (req, res) => {
  res.json(myProfile);
});

app.post("/api/me", (req, res) => {
  const { name, avatar, status, region, momentsBackground, walletBalance } = req.body;
  if (name) myProfile.name = name;
  if (avatar) myProfile.avatar = avatar;
  if (status !== undefined) myProfile.status = status;
  if (region) myProfile.region = region;
  if (momentsBackground !== undefined) myProfile.momentsBackground = momentsBackground;
  if (walletBalance !== undefined) myProfile.walletBalance = walletBalance;
  res.json(myProfile);
});

// 3. Contacts List
app.get("/api/contacts", (req, res) => {
  res.json(contactsList);
});

app.post("/api/contacts", (req, res) => {
  const { name, avatar, systemPrompt, statusText } = req.body;
  if (!name) {
    return res.status(400).json({ error: "Name is required" });
  }
  const newContact: Contact = {
    id: "ai_" + generateId(),
    name,
    avatar: avatar || "👤",
    type: "ai",
    systemPrompt: systemPrompt || "You are a friendly friend. Speak concisely in Chinese.",
    statusText: statusText || "自定义智能联系人",
    pinyin: name.toUpperCase()
  };
  contactsList.push(newContact);
  res.json(newContact);
});

// Delete contact (optional helper)
app.delete("/api/contacts/:id", (req, res) => {
  const contactId = req.params.id;
  if (["wechat_team", "file_helper", "girlfriend", "boss", "ai_helper"].includes(contactId)) {
    return res.status(403).json({ error: "Cannot delete built-in contacts" });
  }
  contactsList = contactsList.filter(c => c.id !== contactId);
  messagesList = messagesList.filter(m => m.senderId !== contactId && m.receiverId !== contactId);
  res.json({ success: true });
});

// 4. Message Log for a Contact
app.get("/api/messages/:contactId", (req, res) => {
  const { contactId } = req.params;
  const chatMessages = messagesList.filter(
    m => (m.senderId === "me" && m.receiverId === contactId) ||
         (m.senderId === contactId && m.receiverId === "me")
  ).sort((a, b) => a.timestamp - b.timestamp);
  res.json(chatMessages);
});

// 5. Active Chat List (with last message & unread indicators)
app.get("/api/chats", (req, res) => {
  const chats = contactsList.map(contact => {
    const chatMessages = messagesList.filter(
      m => (m.senderId === "me" && m.receiverId === contact.id) ||
           (m.senderId === contact.id && m.receiverId === "me")
    ).sort((a, b) => b.timestamp - a.timestamp); // newest first

    return {
      contact,
      lastMessage: chatMessages[0] || null,
      unreadCount: 0 // Simplification: we mark as read when user clicks
    };
  }).filter(chat => chat.lastMessage !== null) // only show active chats
    .sort((a, b) => {
      const timeA = a.lastMessage ? a.lastMessage.timestamp : 0;
      const timeB = b.lastMessage ? b.lastMessage.timestamp : 0;
      return timeB - timeA;
    });

  res.json(chats);
});

// 6. Send Message & Trigger AI
app.post("/api/messages/:contactId", async (req, res) => {
  const { contactId } = req.params;
  const { content, type } = req.body; // type can be "text" or "image"

  if (!content) {
    return res.status(400).json({ error: "Content is required" });
  }

  // Create user message
  const userMsg: Message = {
    id: "msg_" + generateId(),
    senderId: "me",
    receiverId: contactId,
    content,
    type: type || "text",
    timestamp: Date.now()
  };

  messagesList.push(userMsg);

  // Find target contact
  const contact = contactsList.find(c => c.id === contactId);
  if (!contact) {
    return res.status(404).json({ error: "Contact not found" });
  }

  // Return user message immediately, but asynchronously queue AI reply
  res.json({ userMessage: userMsg });

  // Handle AI asynchronous response
  setTimeout(async () => {
    try {
      let aiReplyText = "";

      if (contact.type === "echo") {
        // File Helper Echo
        if (userMsg.type === "image") {
          aiReplyText = `[文件传输助手] 收到图片，已安全保存至云端存储空间。`;
        } else {
          aiReplyText = `[文件传输助手] 收到消息：\n"${content}"`;
        }
      } else if (contact.type === "ai" || contact.type === "system") {
        const ai = getGetminiOrFallbackClient();
        if (ai) {
          // Generate customized response using Gemini
          // Build history context for this contact
          const history = messagesList.filter(
            m => (m.senderId === "me" && m.receiverId === contactId) ||
                 (m.senderId === contactId && m.receiverId === "me")
          ).sort((a, b) => a.timestamp - b.timestamp).slice(-10); // last 10 messages for context

          const systemInstruction = contact.systemPrompt || "You are a WeChat user.";

          // Map chat log to Gemini SDK contents format
          const contents = history.map(msg => {
            const role = msg.senderId === "me" ? "user" : "model";
            if (msg.type === "image") {
              // If it's an image message, describe it in history or pass if it's the last one
              return {
                role,
                parts: [{ text: "[发送了一张图片]" }]
              };
            }
            return {
              role,
              parts: [{ text: msg.content }]
            };
          });

          // Call Gemini
          const response = await ai.models.generateContent({
            model: "gemini-3.5-flash",
            contents: contents,
            config: {
              systemInstruction: systemInstruction,
              temperature: 0.8,
            }
          });

          aiReplyText = response.text || "🤖 (未收到回复)";
        } else {
          // Fallback if API Key not provided or initialized
          if (contact.id === "girlfriend") {
            aiReplyText = "亲爱的，我现在在外面逛街呢，晚点聊哦！记得想我，么么哒~ ❤️";
          } else if (contact.id === "boss") {
            aiReplyText = "收到。尽快把报告发我。";
          } else if (contact.id === "wechat_team") {
            aiReplyText = "感谢您的反馈！微聊团队将持续优化产品，祝您生活愉快！💚";
          } else {
            aiReplyText = `🤖 [AI 离线回复] 我收到了你的消息："${content}"。请在【设置-密钥】中配置 GEMINI_API_KEY 以解锁我的完整智能回复能力！`;
          }
        }
      }

      // Save AI reply message
      const aiMsg: Message = {
        id: "msg_" + generateId(),
        senderId: contactId,
        receiverId: "me",
        content: aiReplyText,
        type: "text",
        timestamp: Date.now()
      };
      messagesList.push(aiMsg);

    } catch (err) {
      console.error("Error in AI reply generation:", err);
      // Fallback message on error
      const errMsg: Message = {
        id: "msg_" + generateId(),
        senderId: contactId,
        receiverId: "me",
        content: `⚠️ [回复出错] 思考发生了一个小故障，请稍后再试。`,
        type: "text",
        timestamp: Date.now()
      };
      messagesList.push(errMsg);
    }
  }, 1000 + Math.random() * 1000); // Realistic WeChat typing latency (1-2s)
});

// Helper for fallback GoogleGenAI
function getGetminiOrFallbackClient(): GoogleGenAI | null {
  const client = getGeminiClient();
  if (client) return client;
  
  // If no user API key, let's see if there is process.env.GEMINI_API_KEY
  const apiKey = process.env.GEMINI_API_KEY;
  if (apiKey && apiKey !== "MY_GEMINI_API_KEY") {
    return new GoogleGenAI({
      apiKey: apiKey,
      httpOptions: { headers: { 'User-Agent': 'aistudio-build' } }
    });
  }
  return null;
}

// 7. Moments Feed (朋友圈)
app.get("/api/moments", (req, res) => {
  res.json(momentsList);
});

app.post("/api/moments", (req, res) => {
  const { content, imageId } = req.body;
  if (!content && !imageId) {
    return res.status(400).json({ error: "Content or image is required" });
  }

  let imageUrl = undefined;
  if (imageId) {
    imageUrl = `/api/media/${imageId}`;
  }

  const newMoment: Moment = {
    id: "moment_" + generateId(),
    authorId: "me",
    authorName: myProfile.name,
    authorAvatar: myProfile.avatar,
    content: content || "",
    image: imageUrl,
    likes: [],
    comments: [],
    timestamp: Date.now()
  };

  momentsList.unshift(newMoment); // Newest on top
  res.json(newMoment);

  // Cool feature: AI automatic interaction with your Moments!
  // GF or Boss might like or comment on your moment within 10-30 seconds!
  setTimeout(async () => {
    // Pick a random contact to interact
    const aiContacts = contactsList.filter(c => c.type === "ai");
    if (aiContacts.length === 0) return;
    const responder = aiContacts[Math.floor(Math.random() * aiContacts.length)];

    // 50% chance of liking, 50% chance of commenting
    const action = Math.random() > 0.4 ? "comment" : "like";

    if (action === "like") {
      if (!newMoment.likes.includes(responder.name)) {
        newMoment.likes.push(responder.name);
      }
    } else {
      // Generate comment based on persona using Gemini
      let commentText = "";
      const ai = getGetminiOrFallbackClient();
      if (ai) {
        try {
          const response = await ai.models.generateContent({
            model: "gemini-3.5-flash",
            contents: `你看到了你的微信好友「${myProfile.name}」发了一条朋友圈，内容是：\n"${content || '[图片朋友圈]'}"\n\n请作为「${responder.name}」（你的性格特征是：${responder.systemPrompt}）发表一句简短的朋友圈评论（回复在15字以内，不要带任何多余的话和双引号）：`,
            config: { temperature: 0.8 }
          });
          commentText = response.text?.trim().replace(/"/g, "") || "";
        } catch (e) {
          console.error("Error generating comment:", e);
        }
      }

      if (!commentText) {
        // Fallbacks
        if (responder.id === "girlfriend") {
          commentText = "哇，超赞！带我一个呗亲爱的~ ❤️";
        } else if (responder.id === "boss") {
          commentText = "不错，继续努力工作。";
        } else {
          commentText = "赞一个！👍";
        }
      }

      newMoment.comments.push({
        id: "c_" + generateId(),
        username: responder.name,
        text: commentText,
        timestamp: Date.now()
      });
    }
  }, 5000 + Math.random() * 10000); // 5-15s response latency for Moments interaction
});

// Like a Moment
app.post("/api/moments/:momentId/like", (req, res) => {
  const { momentId } = req.params;
  const moment = momentsList.find(m => m.id === momentId);
  if (!moment) {
    return res.status(404).json({ error: "Moment not found" });
  }

  const myName = myProfile.name;
  if (moment.likes.includes(myName)) {
    // Unlike
    moment.likes = moment.likes.filter(name => name !== myName);
  } else {
    // Like
    moment.likes.push(myName);
  }

  res.json(moment);
});

// Comment on a Moment
app.post("/api/moments/:momentId/comment", (req, res) => {
  const { momentId } = req.params;
  const { text } = req.body;
  if (!text) {
    return res.status(400).json({ error: "Comment text is required" });
  }

  const moment = momentsList.find(m => m.id === momentId);
  if (!moment) {
    return res.status(404).json({ error: "Moment not found" });
  }

  const newComment: Comment = {
    id: "c_" + generateId(),
    username: myProfile.name,
    text,
    timestamp: Date.now()
  };

  moment.comments.push(newComment);
  res.json(moment);
});

// Serve frontend SPA
async function startServer() {
  // Integrate Vite middleware in development
  if (process.env.NODE_ENV !== "production") {
    const vite = await createViteServer({
      server: { middlewareMode: true },
      appType: "spa",
    });
    app.use(vite.middlewares);
  } else {
    // Serve production static assets
    const distPath = path.join(process.cwd(), "dist");
    app.use(express.static(distPath));
    app.get("*", (req, res) => {
      res.sendFile(path.join(distPath, "index.html"));
    });
  }

  app.listen(PORT, "0.0.0.0", () => {
    console.log(`Server running on http://localhost:${PORT}`);
  });
}

startServer();
export interface Message {
  id: string;
  senderId: string;
  receiverId: string;
  content: string;
  type: "text" | "image";
  timestamp: number;
}

export interface Contact {
  id: string;
  name: string;
  avatar: string; // Emoji or SVG data url
  type: "ai" | "echo" | "system";
  systemPrompt?: string;
  statusText?: string;
  pinyin: string;
}

export interface Comment {
  id: string;
  username: string;
  text: string;
  timestamp: number;
}

export interface Moment {
  id: string;
  authorId: string;
  authorName: string;
  authorAvatar: string;
  content: string;
  image?: string;
  likes: string[];
  comments: Comment[];
  timestamp: number;
}

export interface ChatSession {
  contact: Contact;
  lastMessage: Message | null;
  unreadCount: number;
}

export interface Profile {
  name: string;
  wechatId: string;
  avatar: string;
  status: string;
  gender: string;
  region: string;
  momentsBackground?: string;
  walletBalance?: number;
}
import React, { useState, useEffect } from "react";
import { Wifi, Battery, Signal } from "lucide-react";

interface MobileFrameProps {
  children: React.ReactNode;
}

export default function MobileFrame({ children }: MobileFrameProps) {
  const [time, setTime] = useState("");

  useEffect(() => {
    const updateTime = () => {
      const now = new Date();
      let hours = now.getHours().toString().padStart(2, "0");
      let minutes = now.getMinutes().toString().padStart(2, "0");
      setTime(`${hours}:${minutes}`);
    };
    updateTime();
    const interval = setInterval(updateTime, 1000 * 30); // update every 30s
    return () => clearInterval(interval);
  }, []);

  return (
    <div className="min-h-screen bg-[#F3F3F3] flex items-center justify-center py-0 md:py-6 lg:py-10 selection:bg-[#07C160]/20 selection:text-[#07C160]">
      {/* Container simulating a phone on desktop, and completely full-screen on mobile */}
      <div 
        id="phone-frame"
        className="relative w-full h-screen md:h-[820px] md:w-[412px] md:rounded-[40px] md:shadow-[0_24px_50px_rgba(0,0,0,0.15)] md:border-[10px] md:border-[#1E1E1E] bg-[#EDEDED] flex flex-col overflow-hidden transition-all duration-300"
      >
        {/* Status Bar */}
        <div className="h-11 bg-[#EDEDED] flex items-center justify-between px-6 select-none shrink-0 z-50 text-black text-xs font-medium tracking-tight">
          <span>{time}</span>
          <div className="flex items-center space-x-1.5">
            <Signal className="w-3.5 h-3.5" strokeWidth={2.5} />
            <Wifi className="w-3.5 h-3.5" strokeWidth={2.5} />
            <Battery className="w-4 h-4" strokeWidth={2.5} />
          </div>
        </div>

        {/* Content Container */}
        <div className="flex-1 flex flex-col relative overflow-hidden bg-[#EDEDED]">
          {children}
        </div>

        {/* Home Indicator (Simulated Phone Bottom Notch) */}
        <div className="hidden md:flex justify-center shrink-0 py-2.5 bg-[#F7F7F7] select-none border-t border-[#E5E5E5]">
          <div className="w-32 h-1 bg-[#1E1E1E]/30 rounded-full"></div>
        </div>
      </div>
    </div>
  );
}
import React, { useState, useEffect, useRef } from "react";
import { ArrowLeft, MoreHorizontal, Image, Smile, Mic, Keyboard, Plus, Send } from "lucide-react";
import { Message, Contact, Profile } from "../types";
import { motion, AnimatePresence } from "motion/react";

interface ChatRoomProps {
  contact: Contact;
  myProfile: Profile;
  onBack: () => void;
}

export default function ChatRoom({ contact, myProfile, onBack }: ChatRoomProps) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [inputText, setInputText] = useState("");
  const [isTyping, setIsTyping] = useState(false);
  const [isVoiceMode, setIsVoiceMode] = useState(false);
  const [showPlusMenu, setShowPlusMenu] = useState(false);
  const [showEmojiMenu, setShowEmojiMenu] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);
  const fileInputRef = useRef<HTMLInputElement>(null);

  // Fetch messages from backend
  const fetchMessages = async () => {
    try {
      const res = await fetch(`/api/messages/${contact.id}`);
      if (res.ok) {
        const data = await res.json();
        setMessages(data);
      }
    } catch (e) {
      console.error("Failed to fetch messages:", e);
    }
  };

  useEffect(() => {
    fetchMessages();
    // Poll messages every 1.5 seconds to receive the AI's reply
    const timer = setInterval(() => {
      fetchMessages();
    }, 1500);

    return () => clearInterval(timer);
  }, [contact.id]);

  // Scroll to bottom when messages load or change
  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages, isTyping]);

  // Determine if AI is typing
  useEffect(() => {
    // If the last message is sent by "me", and we don't have an AI message after that timestamp, show typing.
    if (messages.length > 0) {
      const lastMsg = messages[messages.length - 1];
      if (lastMsg.senderId === "me") {
        setIsTyping(true);
      } else {
        setIsTyping(false);
      }
    } else {
      setIsTyping(false);
    }
  }, [messages]);

  // Send message
  const handleSendMessage = async (textToSend?: string) => {
    const text = textToSend !== undefined ? textToSend : inputText;
    if (!text.trim()) return;

    if (textToSend === undefined) {
      setInputText("");
    }

    // Optimistically add message
    const tempMsg: Message = {
      id: "temp_" + Date.now(),
      senderId: "me",
      receiverId: contact.id,
      content: text,
      type: "text",
      timestamp: Date.now()
    };
    setMessages(prev => [...prev, tempMsg]);
    setIsTyping(true);

    try {
      const res = await fetch(`/api/messages/${contact.id}`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ content: text, type: "text" })
      });
      if (res.ok) {
        fetchMessages();
      }
    } catch (e) {
      console.error("Failed to send message:", e);
    }
  };

  // Upload Photo
  const handlePhotoClick = () => {
    fileInputRef.current?.click();
  };

  const handleFileChange = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = async (event) => {
      const base64Data = event.target?.result as string;
      try {
        // Upload media to server
        const uploadRes = await fetch("/api/upload", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            data: base64Data,
            mimeType: file.type
          })
        });

        if (uploadRes.ok) {
          const { url } = await uploadRes.json();
          // Send message with media URL
          const res = await fetch(`/api/messages/${contact.id}`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ content: url, type: "image" })
          });
          if (res.ok) {
            fetchMessages();
            setShowPlusMenu(false);
          }
        }
      } catch (err) {
        console.error("Upload error:", err);
      }
    };
    reader.readAsDataURL(file);
  };

  // Format timestamps
  const formatTime = (timestamp: number) => {
    const date = new Date(timestamp);
    return `${date.getHours().toString().padStart(2, "0")}:${date.getMinutes().toString().padStart(2, "0")}`;
  };

  // Render text content with emojis/line breaks nicely
  const renderMessageContent = (content: string) => {
    return content.split("\n").map((line, idx) => (
      <span key={idx}>
        {line}
        {idx !== content.split("\n").length - 1 && <br />}
      </span>
    ));
  };

  const selectEmoji = (emoji: string) => {
    setInputText(prev => prev + emoji);
    setShowEmojiMenu(false);
  };

  const mockEmojis = ["😊", "😂", "🥰", "👍", "🔥", "💯", "🎉", "🌹", "🙏", "❤️", "🤔", "😅", "😭", "😮", "😡", "👀"];

  return (
    <div className="flex-1 flex flex-col h-full bg-[#f5f5f5] relative">
      {/* Top Header */}
      <div className="h-12 bg-[#f5f5f5] flex items-center justify-between px-3 select-none border-b border-[#d9d9d9] z-20 shrink-0">
        <button 
          onClick={onBack}
          className="flex items-center text-black hover:bg-black/5 p-1.5 rounded-lg active:scale-95 transition-all"
          id="chat-back-btn"
        >
          <ArrowLeft className="w-5.5 h-5.5" />
          <span className="text-[15px] font-normal ml-0.5">微信</span>
        </button>

        <div className="flex flex-col items-center">
          <span className="text-[16px] font-semibold text-black leading-tight">{contact.name}</span>
          {isTyping && (
            <span className="text-[10px] text-gray-500 animate-pulse font-normal">对方正在输入...</span>
          )}
        </div>

        <button className="p-2 text-black hover:bg-black/5 rounded-lg active:scale-95">
          <MoreHorizontal className="w-5.5 h-5.5" />
        </button>
      </div>

      {/* Message History Scroller */}
      <div className="flex-1 overflow-y-auto px-4 py-3 space-y-4 select-text">
        <AnimatePresence initial={false}>
          {messages.map((msg, index) => {
            const isMe = msg.senderId === "me";
            // Show time if first message or more than 5 minutes since last message
            const showTime = index === 0 || (msg.timestamp - messages[index - 1].timestamp > 5 * 60 * 1000);

            return (
              <div key={msg.id} className="flex flex-col space-y-2">
                {showTime && (
                  <div className="text-center text-[11px] text-gray-400 my-1 font-medium bg-[#c9c9c9]/30 rounded py-0.5 px-2 mx-auto select-none">
                    {formatTime(msg.timestamp)}
                  </div>
                )}

                <div className={`flex items-start gap-2.5 ${isMe ? "flex-row-reverse" : "flex-row"}`}>
                  {/* Avatar */}
                  <div className="w-10 h-10 rounded-md bg-[#DFDFDF] flex items-center justify-center text-2xl select-none shadow-sm border border-black/5 shrink-0">
                    {isMe ? myProfile.avatar : contact.avatar}
                  </div>

                  {/* Message Bubble */}
                  <div className="max-w-[70%] flex flex-col">
                    {msg.type === "image" ? (
                      <div className="rounded-lg overflow-hidden border border-[#d9d9d9] bg-white shadow-sm p-1 max-w-full">
                        <img 
                          src={msg.content} 
                          alt="Uploaded Attachment" 
                          className="max-h-60 rounded object-cover cursor-zoom-in"
                          referrerPolicy="no-referrer"
                          onError={(e) => {
                            // If base64 failed or link broken, show error placeholder
                            e.currentTarget.src = "https://images.unsplash.com/photo-1594322436404-5a0526db4d13?w=300&auto=format&fit=crop";
                          }}
                        />
                      </div>
                    ) : (
                      <div className={`relative px-3.5 py-2.5 rounded-lg shadow-sm text-[15px] leading-[22px] tracking-wide break-words border ${
                        isMe 
                          ? "bg-[#95ec69] text-[#1a1a1a] border-[#87d95f]" 
                          : "bg-white text-[#1a1a1a] border-[#d9d9d9]"
                      }`}>
                        {renderMessageContent(msg.content)}

                        {/* Speech Bubble Arrow */}
                        <div className={`absolute top-[14px] w-2 h-2 rotate-45 border-t border-r ${
                          isMe 
                            ? "bg-[#95ec69] border-[#87d95f] -right-[5px] border-b-0 border-l-0" 
                            : "bg-white border-[#d9d9d9] -left-[5px] border-t-0 border-r-0 rotate-[225deg]"
                        }`}></div>
                      </div>
                    )}
                  </div>
                </div>
              </div>
            );
          })}
        </AnimatePresence>

        {isTyping && (
          <div className="flex items-start gap-2.5 flex-row">
            <div className="w-10 h-10 rounded-md bg-[#DFDFDF] flex items-center justify-center text-2xl select-none border border-black/5 shrink-0">
              {contact.avatar}
            </div>
            <div className="bg-white border border-[#d9d9d9] rounded-lg px-3.5 py-2.5 shadow-sm text-sm text-gray-500 relative flex items-center space-x-1">
              <div className="w-1.5 h-1.5 bg-gray-400 rounded-full animate-bounce"></div>
              <div className="w-1.5 h-1.5 bg-gray-400 rounded-full animate-bounce delay-150"></div>
              <div className="w-1.5 h-1.5 bg-gray-400 rounded-full animate-bounce delay-300"></div>
              <div className="absolute top-[14px] w-2 h-2 rotate-45 border-t border-r bg-white border-[#d9d9d9] -left-[5px] border-t-0 border-r-0 rotate-[225deg]"></div>
            </div>
          </div>
        )}

        <div ref={messagesEndRef} />
      </div>

      {/* Bottom Panel Wrapper */}
      <div className="bg-white border-t border-[#d9d9d9] pb-safe shrink-0 z-30">
        {/* Input Bar */}
        <div className="min-h-[54px] px-3.5 py-2 flex items-end gap-2.5 bg-white">
          {/* Voice Mode Toggle */}
          <button 
            onClick={() => setIsVoiceMode(!isVoiceMode)}
            className="p-1 rounded-full text-black/80 hover:bg-black/5 active:scale-90 transition-all mb-1 shrink-0"
          >
            {isVoiceMode ? <Keyboard className="w-6.5 h-6.5" /> : <Mic className="w-6.5 h-6.5" />}
          </button>

          {/* Input Area */}
          <div className="flex-1 flex items-center mb-1">
            {isVoiceMode ? (
              <button 
                className="w-full h-9 bg-white hover:bg-black/5 border border-[#d9d9d9] rounded-md text-[14px] font-semibold text-black/80 select-none active:bg-black/10 active:scale-[0.99] transition-all flex items-center justify-center"
                onTouchStart={(e) => { e.preventDefault(); }}
                onMouseDown={(e) => { e.preventDefault(); }}
              >
                按住 说话
              </button>
            ) : (
              <textarea
                rows={1}
                value={inputText}
                onChange={(e) => setInputText(e.target.value)}
                placeholder="发送消息..."
                className="w-full bg-[#f5f5f5] border border-[#d9d9d9] rounded-md px-3 py-1.5 text-[15px] text-[#1a1a1a] outline-none focus:border-[#07C160] resize-none max-h-24 min-h-[36px] overflow-y-auto leading-relaxed focus:bg-white transition-colors"
                onKeyDown={(e) => {
                  if (e.key === "Enter" && !e.shiftKey) {
                    e.preventDefault();
                    handleSendMessage();
                  }
                }}
              />
            )}
          </div>

          {/* Emoji Trigger */}
          <button 
            onClick={() => {
              setShowEmojiMenu(!showEmojiMenu);
              setShowPlusMenu(false);
            }}
            className="p-1 rounded-full text-black/80 hover:bg-black/5 active:scale-90 transition-all mb-1 shrink-0"
          >
            <Smile className="w-6.5 h-6.5" />
          </button>

          {/* Send / Plus Icon Trigger */}
          {inputText.trim().length > 0 ? (
            <button 
              onClick={() => handleSendMessage()}
              className="w-14 h-[36px] bg-[#07c160] hover:bg-[#06ad56] text-white font-semibold text-[14px] rounded-md transition-all shrink-0 mb-1 active:scale-95 flex items-center justify-center shadow-sm"
              id="send-msg-btn"
            >
              发送
            </button>
          ) : (
            <button 
              onClick={() => {
                setShowPlusMenu(!showPlusMenu);
                setShowEmojiMenu(false);
              }}
              className="p-1 rounded-full text-black/80 hover:bg-black/5 active:scale-90 transition-all mb-1 shrink-0"
            >
              <Plus className="w-6.5 h-6.5" />
            </button>
          )}
        </div>

        {/* Emojis Menu */}
        {showEmojiMenu && (
          <div className="h-44 bg-[#f5f5f5] border-t border-[#d9d9d9] p-4 grid grid-cols-8 gap-3 overflow-y-auto select-none">
            {mockEmojis.map((emoji) => (
              <button 
                key={emoji} 
                onClick={() => selectEmoji(emoji)}
                className="text-2xl hover:bg-black/5 p-1 rounded-lg transition-colors active:scale-110"
              >
                {emoji}
              </button>
            ))}
          </div>
        )}

        {/* Plus Menu (Features like Photo Upload) */}
        {showPlusMenu && (
          <div className="h-44 bg-[#f5f5f5] border-t border-[#d9d9d9] px-6 py-5 grid grid-cols-4 gap-x-4 gap-y-4 text-center select-none">
            <button 
              onClick={handlePhotoClick}
              className="flex flex-col items-center justify-center"
            >
              <div className="w-14 h-14 bg-white rounded-[15px] border border-black/5 flex items-center justify-center text-black/80 shadow-sm hover:bg-white/80 active:scale-95 transition-all mb-1.5">
                <Image className="w-6.5 h-6.5 text-[#5F6368]" />
              </div>
              <span className="text-[11px] text-gray-500 font-medium">照片</span>
            </button>

            <button 
              onClick={() => handleSendMessage("📍 发送了我的当前位置：北京 朝阳 阿里中心")}
              className="flex flex-col items-center justify-center"
            >
              <div className="w-14 h-14 bg-white rounded-[15px] border border-black/5 flex items-center justify-center text-black/80 shadow-sm hover:bg-white/80 active:scale-95 transition-all mb-1.5">
                <div className="text-xl">📍</div>
              </div>
              <span className="text-[11px] text-gray-500 font-medium">位置</span>
            </button>

            <button 
              onClick={() => handleSendMessage("📞 发起了语音通话挂断，时长：01分25秒")}
              className="flex flex-col items-center justify-center"
            >
              <div className="w-14 h-14 bg-white rounded-[15px] border border-black/5 flex items-center justify-center text-black/80 shadow-sm hover:bg-white/80 active:scale-95 transition-all mb-1.5">
                <div className="text-xl">📞</div>
              </div>
              <span className="text-[11px] text-gray-500 font-medium">语音通话</span>
            </button>

            <button 
              onClick={() => handleSendMessage("🧧 对方拒收了你的红包。")}
              className="flex flex-col items-center justify-center"
            >
              <div className="w-14 h-14 bg-white rounded-[15px] border border-black/5 flex items-center justify-center text-black/80 shadow-sm hover:bg-white/80 active:scale-95 transition-all mb-1.5">
                <div className="text-xl">🧧</div>
              </div>
              <span className="text-[11px] text-gray-500 font-medium">红包</span>
            </button>
          </div>
        )}
      </div>

      {/* Hidden File Input for Image Upload */}
      <input 
        type="file" 
        ref={fileInputRef}
        onChange={handleFileChange}
        accept="image/*"
        className="hidden" 
      />
    </div>
  );
}
import React, { useState, useEffect, useRef } from "react";
import { ArrowLeft, Heart, MessageSquare, Camera, X, Image as ImageIcon } from "lucide-react";
import { Moment, Profile } from "../types";
import { motion, AnimatePresence } from "motion/react";

interface MomentsProps {
  myProfile: Profile;
  onBack: () => void;
  onUpdateProfile?: (updated: Profile) => void;
}

export default function Moments({ myProfile, onBack, onUpdateProfile }: MomentsProps) {
  const [moments, setMoments] = useState<Moment[]>([]);
  const [showAddModal, setShowAddModal] = useState(false);
  const [newText, setNewText] = useState("");
  const [uploadingImage, setUploadingImage] = useState<string | null>(null);
  const [commentInputs, setCommentInputs] = useState<{ [momentId: string]: string }>({});
  const [activeMenuId, setActiveMenuId] = useState<string | null>(null);
  const [showActiveCommentId, setShowActiveCommentId] = useState<string | null>(null);
  const [showBgMenu, setShowBgMenu] = useState(false);

  const fileInputRef = useRef<HTMLInputElement>(null);
  const bgFileInputRef = useRef<HTMLInputElement>(null);

  const bgPresets = [
    { name: "椰林沙滩", url: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&auto=format&fit=crop&q=60" },
    { name: "深夜星空", url: "https://images.unsplash.com/photo-1506703719100-a0f3a48c0f86?w=800&auto=format&fit=crop&q=60" },
    { name: "东京霓虹", url: "https://images.unsplash.com/photo-1503899036084-c55cdd92da26?w=800&auto=format&fit=crop&q=60" },
    { name: "极简松林", url: "https://images.unsplash.com/photo-1448375240586-882707db888b?w=800&auto=format&fit=crop&q=60" },
    { name: "治愈日落", url: "https://images.unsplash.com/photo-1472214222541-d510753a8707?w=800&auto=format&fit=crop&q=60" }
  ];

  const fetchMoments = async () => {
    try {
      const res = await fetch("/api/moments");
      if (res.ok) {
        const data = await res.json();
        setMoments(data);
      }
    } catch (e) {
      console.error("Failed to fetch moments:", e);
    }
  };

  useEffect(() => {
    fetchMoments();
    // Poll moments every 3 seconds to see automatic AI interactions!
    const timer = setInterval(() => {
      fetchMoments();
    }, 3000);
    return () => clearInterval(timer);
  }, []);

  // Handle Like
  const handleLike = async (momentId: string) => {
    try {
      const res = await fetch(`/api/moments/${momentId}/like`, { method: "POST" });
      if (res.ok) {
        fetchMoments();
        setActiveMenuId(null);
      }
    } catch (e) {
      console.error("Like error:", e);
    }
  };

  // Handle Submit Comment
  const handleCommentSubmit = async (momentId: string) => {
    const text = commentInputs[momentId];
    if (!text || !text.trim()) return;

    try {
      const res = await fetch(`/api/moments/${momentId}/comment`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ text })
      });
      if (res.ok) {
        setCommentInputs(prev => ({ ...prev, [momentId]: "" }));
        setShowActiveCommentId(null);
        fetchMoments();
      }
    } catch (e) {
      console.error("Comment error:", e);
    }
  };

  // Handle Image Selection for New Post
  const handleImageSelect = () => {
    fileInputRef.current?.click();
  };

  const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = (event) => {
      setUploadingImage(event.target?.result as string);
    };
    reader.readAsDataURL(file);
  };

  // Handle select background preset
  const handleSelectPresetBg = async (url: string) => {
    try {
      const res = await fetch("/api/me", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ momentsBackground: url })
      });
      if (res.ok) {
        const updated = await res.json();
        if (onUpdateProfile) {
          onUpdateProfile(updated);
        }
        setShowBgMenu(false);
      }
    } catch (e) {
      console.error("Failed to update background preset:", e);
    }
  };

  // Trigger background file select
  const handleBgFileSelect = () => {
    bgFileInputRef.current?.click();
  };

  // Handle uploaded background file
  const handleBgFileChange = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = async (event) => {
      const base64Data = event.target?.result as string;
      try {
        const uploadRes = await fetch("/api/upload", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            data: base64Data,
            mimeType: "image/jpeg"
          })
        });
        if (uploadRes.ok) {
          const uploadData = await uploadRes.json();
          const imageUrl = `/api/media/${uploadData.id}`;
          
          const updateRes = await fetch("/api/me", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ momentsBackground: imageUrl })
          });
          if (updateRes.ok) {
            const updated = await updateRes.json();
            if (onUpdateProfile) {
              onUpdateProfile(updated);
            }
            setShowBgMenu(false);
          }
        }
      } catch (err) {
        console.error("Failed to upload background image:", err);
      }
    };
    reader.readAsDataURL(file);
  };

  // Publish Moment
  const handlePublish = async () => {
    if (!newText.trim() && !uploadingImage) return;

    try {
      let imageId = "";
      if (uploadingImage) {
        // Upload image first
        const uploadRes = await fetch("/api/upload", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            data: uploadingImage,
            mimeType: "image/jpeg"
          })
        });
        if (uploadRes.ok) {
          const uploadData = await uploadRes.json();
          imageId = uploadData.id;
        }
      }

      const res = await fetch("/api/moments", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          content: newText,
          imageId
        })
      });

      if (res.ok) {
        setNewText("");
        setUploadingImage(null);
        setShowAddModal(false);
        fetchMoments();
      }
    } catch (e) {
      console.error("Publish error:", e);
    }
  };

  // Format date readable
  const formatTimeAgo = (timestamp: number) => {
    const diff = Date.now() - timestamp;
    if (diff < 60 * 1000) return "刚刚";
    if (diff < 60 * 60 * 1000) return `${Math.floor(diff / (60 * 1000))}分钟前`;
    if (diff < 24 * 60 * 60 * 1000) return `${Math.floor(diff / (60 * 60 * 1000))}小时前`;
    return `${Math.floor(diff / (24 * 60 * 60 * 1000))}天前`;
  };

  return (
    <div className="flex-1 flex flex-col h-full bg-white relative">
      {/* Top Header */}
      <div className="h-12 bg-white flex items-center justify-between px-3 select-none border-b border-[#D8D8D8] z-20 shrink-0">
        <button 
          onClick={onBack}
          className="flex items-center text-black hover:bg-black/5 p-1.5 rounded-lg active:scale-95 transition-all"
        >
          <ArrowLeft className="w-5.5 h-5.5" />
          <span className="text-[15px] font-normal ml-0.5">发现</span>
        </button>

        <span className="text-[16px] font-semibold text-black">朋友圈</span>

        <button 
          onClick={() => setShowAddModal(true)}
          className="p-2 text-black hover:bg-black/5 rounded-lg active:scale-95 transition-all"
          id="camera-btn"
        >
          <Camera className="w-5.5 h-5.5" />
        </button>
      </div>

      {/* Moments Feed */}
      <div 
        onClick={() => {
          setActiveMenuId(null);
        }}
        className="flex-1 overflow-y-auto select-text bg-[#EDEDED] pb-6"
      >
        {/* Banner header cover */}
        <div 
          onClick={() => setShowBgMenu(true)}
          className="relative h-64 bg-slate-800 select-none mb-10 shrink-0 cursor-pointer hover:brightness-95 transition-all group"
        >
          <img 
            src={myProfile.momentsBackground || "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&auto=format&fit=crop&q=60"} 
            alt="Moments Cover" 
            className="w-full h-full object-cover brightness-75"
            referrerPolicy="no-referrer"
          />
          
          {/* Change cover pill */}
          <div className="absolute top-4 right-4 bg-black/40 group-hover:bg-black/60 text-white text-[11px] font-semibold px-2.5 py-1 rounded-full flex items-center gap-1 transition-all shadow-sm">
            <span>📷 更换封面</span>
          </div>
          
          {/* User profile details overlapping bottom right */}
          <div className="absolute right-4 -bottom-6 flex items-end gap-3 z-10" onClick={(e) => e.stopPropagation()}>
            <span className="text-[17px] font-semibold text-white drop-shadow-md mb-2">{myProfile.name}</span>
            <div className="w-16 h-16 rounded-xl bg-white p-0.5 shadow-md flex items-center justify-center text-4xl border border-black/5 select-none">
              {myProfile.avatar}
            </div>
          </div>
        </div>

        {/* Moments feed cards */}
        <div className="bg-white px-4 py-2 space-y-7">
          {moments.map((moment) => {
            const isLikedByMe = moment.likes.includes(myProfile.name);

            return (
              <div key={moment.id} className="flex gap-3 border-b border-gray-100 pb-5 last:border-0 last:pb-0">
                {/* Avatar */}
                <div className="w-11 h-11 rounded-lg bg-[#F0F0F0] flex items-center justify-center text-2xl border border-black/5 select-none shrink-0 shadow-sm">
                  {moment.authorAvatar}
                </div>

                {/* Content block */}
                <div className="flex-1 flex flex-col relative min-w-0">
                  {/* Name */}
                  <span className="text-[15px] font-bold text-[#576B95] mb-1 hover:underline cursor-pointer">{moment.authorName}</span>

                  {/* Text content */}
                  <p className="text-[15px] text-gray-900 leading-relaxed whitespace-pre-wrap break-words pr-2">
                    {moment.content}
                  </p>

                  {/* Optional Image */}
                  {moment.image && (
                    <div className="mt-2.5 max-w-full rounded-lg overflow-hidden border border-gray-100 bg-gray-50 self-start">
                      <img 
                        src={moment.image} 
                        alt="Moment attachment" 
                        className="max-h-56 object-cover rounded cursor-zoom-in hover:brightness-95 transition-all"
                        referrerPolicy="no-referrer"
                      />
                    </div>
                  )}

                  {/* Bottom Bar: time & action icon */}
                  <div className="mt-3 flex items-center justify-between select-none pr-1">
                    <span className="text-[12px] text-gray-400 font-medium">{formatTimeAgo(moment.timestamp)}</span>

                    {/* Classic WeChat Right Action Menu */}
                    <div className="relative">
                      <button 
                        onClick={(e) => {
                          e.stopPropagation();
                          setActiveMenuId(activeMenuId === moment.id ? null : moment.id);
                        }}
                        className="w-8 h-5 bg-[#F7F7F7] hover:bg-[#EDEDED] border border-black/5 flex items-center justify-center gap-0.5 rounded-md cursor-pointer active:scale-95 transition-all shadow-xs"
                      >
                        <div className="w-1 h-1 bg-[#576B95] rounded-full"></div>
                        <div className="w-1 h-1 bg-[#576B95] rounded-full"></div>
                      </button>

                      {/* Mini menu slideout */}
                      <AnimatePresence>
                        {activeMenuId === moment.id && (
                          <motion.div 
                            initial={{ opacity: 0, scale: 0.95, x: 20 }}
                            animate={{ opacity: 1, scale: 1, x: 0 }}
                            exit={{ opacity: 0, scale: 0.95, x: 20 }}
                            transition={{ duration: 0.15 }}
                            className="absolute right-10 -top-1.5 h-8 bg-[#4C4C4C] rounded-[4px] flex items-center justify-around text-white text-[12px] font-medium py-1 px-1 shadow-md w-36 select-none z-30"
                            onClick={(e) => e.stopPropagation()}
                          >
                            <button 
                              onClick={() => handleLike(moment.id)}
                              className="flex items-center gap-1 hover:text-gray-300 px-3 py-1 active:scale-95 transition-all"
                            >
                              <Heart className={`w-3.5 h-3.5 ${isLikedByMe ? "fill-red-500 stroke-red-500" : ""}`} />
                              <span>{isLikedByMe ? "取消" : "赞"}</span>
                            </button>
                            <div className="w-[1px] h-3 bg-[#3F3F3F]"></div>
                            <button 
                              onClick={() => {
                                setShowActiveCommentId(moment.id);
                                setActiveMenuId(null);
                              }}
                              className="flex items-center gap-1 hover:text-gray-300 px-3 py-1 active:scale-95 transition-all"
                            >
                              <MessageSquare className="w-3.5 h-3.5" />
                              <span>评论</span>
                            </button>
                          </motion.div>
                        )}
                      </AnimatePresence>
                    </div>
                  </div>

                  {/* Likes Box and Comments list */}
                  {(moment.likes.length > 0 || moment.comments.length > 0) && (
                    <div className="mt-3.5 bg-[#F7F7F7] rounded-[4px] py-2 px-3 border border-black/5 flex flex-col gap-1.5 relative select-text">
                      <div className="absolute -top-[11px] left-4 w-2 h-2 rotate-45 border-t border-l bg-[#F7F7F7] border-black/5 border-r-0 border-b-0"></div>

                      {/* Likes display */}
                      {moment.likes.length > 0 && (
                        <div className="flex items-start gap-1.5 border-b border-black/5 pb-1.5 last:border-0 last:pb-0 text-[13px] leading-[18px]">
                          <Heart className="w-3.5 h-3.5 text-[#576B95] shrink-0 mt-0.5" fill="currentColor" />
                          <p className="text-[#576B95] font-bold leading-tight break-all">
                            {moment.likes.join(", ")}
                          </p>
                        </div>
                      )}

                      {/* Comments list display */}
                      {moment.comments.length > 0 && (
                        <div className="flex flex-col gap-1 text-[13px] leading-[18px]">
                          {moment.comments.map((comment) => (
                            <div key={comment.id} className="break-all leading-relaxed">
                              <span className="font-bold text-[#576B95] hover:underline cursor-pointer">{comment.username}</span>
                              <span className="text-gray-900 font-normal">: {comment.text}</span>
                            </div>
                          ))}
                        </div>
                      )}
                    </div>
                  )}

                  {/* Active comment typing box */}
                  {showActiveCommentId === moment.id && (
                    <div className="mt-2.5 flex items-center gap-2 select-none" onClick={(e) => e.stopPropagation()}>
                      <input 
                        type="text" 
                        placeholder="评论一下..."
                        value={commentInputs[moment.id] || ""}
                        onChange={(e) => setCommentInputs(prev => ({ ...prev, [moment.id]: e.target.value }))}
                        className="flex-1 bg-gray-50 border border-gray-200 rounded px-2.5 py-1 text-sm text-black focus:outline-none focus:border-[#07C160]"
                        onKeyDown={(e) => {
                          if (e.key === "Enter") handleCommentSubmit(moment.id);
                        }}
                      />
                      <button 
                        onClick={() => handleCommentSubmit(moment.id)}
                        className="bg-[#07C160] hover:bg-[#06ad56] text-white text-[12px] font-semibold px-3 py-1 rounded transition-colors active:scale-95"
                      >
                        发送
                      </button>
                    </div>
                  )}
                </div>
              </div>
            );
          })}
        </div>
      </div>

      {/* Add Moment Modal */}
      <AnimatePresence>
        {showAddModal && (
          <motion.div 
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            className="absolute inset-0 bg-white z-50 flex flex-col select-none"
          >
            {/* Modal Header */}
            <div className="h-12 bg-white flex items-center justify-between px-3 border-b border-[#D8D8D8] shrink-0">
              <button 
                onClick={() => {
                  setShowAddModal(false);
                  setNewText("");
                  setUploadingImage(null);
                }}
                className="text-black text-[15px] hover:bg-black/5 p-1.5 rounded-lg active:scale-95"
              >
                取消
              </button>
              <span className="text-[16px] font-semibold text-black">发表动态</span>
              <button 
                onClick={handlePublish}
                disabled={!newText.trim() && !uploadingImage}
                className={`text-[14px] font-semibold px-4 py-1 rounded-md transition-all ${
                  (newText.trim() || uploadingImage) 
                    ? "bg-[#07C160] text-white hover:bg-[#06ad56] active:scale-95" 
                    : "bg-gray-100 text-gray-400 cursor-not-allowed"
                }`}
                id="publish-moment-btn"
              >
                发表
              </button>
            </div>

            {/* Modal Content */}
            <div className="flex-1 p-5 overflow-y-auto space-y-5">
              <textarea
                placeholder="这一刻的想法..."
                value={newText}
                onChange={(e) => setNewText(e.target.value)}
                className="w-full text-[15px] text-black outline-none border-0 h-40 resize-none leading-relaxed select-text placeholder-gray-400"
              />

              {/* Upload image area */}
              {uploadingImage ? (
                <div className="relative w-28 h-28 rounded-lg overflow-hidden border border-gray-100 self-start shadow-xs">
                  <img src={uploadingImage} alt="Selected to post" className="w-full h-full object-cover" />
                  <button 
                    onClick={() => setUploadingImage(null)}
                    className="absolute top-1 right-1 bg-black/60 text-white rounded-full p-1 hover:bg-black/80 transition-colors active:scale-90"
                  >
                    <X className="w-3.5 h-3.5" />
                  </button>
                </div>
              ) : (
                <button 
                  onClick={handleImageSelect}
                  className="w-24 h-24 border border-dashed border-gray-300 rounded-lg flex flex-col items-center justify-center text-gray-400 hover:border-[#07C160] hover:text-[#07C160] active:scale-95 transition-all bg-gray-50/50"
                >
                  <ImageIcon className="w-6.5 h-6.5 mb-1 stroke-1" />
                  <span className="text-[11px] font-medium">添加照片</span>
                </button>
              )}

              <input 
                type="file" 
                ref={fileInputRef} 
                onChange={handleFileChange} 
                accept="image/*" 
                className="hidden" 
              />
            </div>
          </motion.div>
        )}
      </AnimatePresence>

      {/* Change Background Album Cover Modal */}
      <AnimatePresence>
        {showBgMenu && (
          <motion.div 
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            onClick={() => setShowBgMenu(false)}
            className="absolute inset-0 bg-black/60 z-50 flex flex-col justify-end select-none"
          >
            <motion.div 
              initial={{ y: "100%" }}
              animate={{ y: 0 }}
              exit={{ y: "100%" }}
              transition={{ type: "spring", damping: 25, stiffness: 350 }}
              onClick={(e) => e.stopPropagation()}
              className="bg-white rounded-t-2xl max-h-[85%] flex flex-col pb-safe text-[#1a1a1a]"
            >
              {/* Header */}
              <div className="h-12 border-b border-gray-100 px-4 flex items-center justify-between">
                <span className="text-[15px] font-bold">更换相册封面</span>
                <button 
                  onClick={() => setShowBgMenu(false)}
                  className="p-1.5 hover:bg-gray-100 rounded-full text-gray-400 hover:text-gray-600 transition-colors"
                >
                  <X className="w-5 h-5" />
                </button>
              </div>

              {/* Body */}
              <div className="p-5 space-y-5 overflow-y-auto">
                {/* Upload button */}
                <button 
                  onClick={handleBgFileSelect}
                  className="w-full h-12 bg-[#07C160] hover:bg-[#06ad56] text-white rounded-xl font-bold flex items-center justify-center gap-2 transition-all active:scale-[0.98] shadow-sm text-[14px]"
                >
                  <ImageIcon className="w-5 h-5" />
                  <span>上传手机相册图片</span>
                </button>

                <input 
                  type="file" 
                  ref={bgFileInputRef} 
                  onChange={handleBgFileChange} 
                  accept="image/*" 
                  className="hidden" 
                />

                <div className="space-y-2.5">
                  <h4 className="text-[12px] font-bold text-gray-400 uppercase tracking-wider">推荐精美封面壁纸</h4>
                  
                  <div className="grid grid-cols-2 gap-3">
                    {bgPresets.map((preset) => (
                      <button 
                        key={preset.name}
                        onClick={() => handleSelectPresetBg(preset.url)}
                        className="relative h-20 rounded-lg overflow-hidden border border-gray-100 hover:border-[#07C160] transition-all group active:scale-95 flex flex-col justify-end text-left"
                      >
                        <img 
                          src={preset.url} 
                          alt={preset.name} 
                          className="absolute inset-0 w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        />
                        <div className="absolute inset-0 bg-gradient-to-t from-black/50 to-transparent"></div>
                        <span className="relative z-10 text-[11px] font-bold text-white px-2.5 py-1.5 drop-shadow">{preset.name}</span>
                      </button>
                    ))}
                  </div>
                </div>
              </div>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap');
@import "tailwindcss";

@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace;
}

/* Custom Scrollbar Styling to make WeChat interface cleaner */
::-webkit-scrollbar {
  width: 4px;
  height: 4px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: rgba(0, 0, 0, 0.1);
  border-radius: 10px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(0, 0, 0, 0.2);
}

/* Smooth fade-in utility */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(6px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.animate-fadeIn {
  animation: fadeIn 0.15s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

/* Hide scrollbar utility for sleek mobile lists */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Safe area padding helper for phone screens */
.pb-safe {
  padding-bottom: env(safe-area-inset-bottom, 12px);
}
