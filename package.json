import React, { useState, useEffect, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged 
} from 'firebase/auth';
import { 
  getFirestore, 
  collection, 
  doc, 
  setDoc, 
  getDoc, 
  onSnapshot 
} from 'firebase/firestore';
import { 
  Send, 
  UserPlus, 
  Copy, 
  Settings, 
  X, 
  MessageSquare, 
  ChevronLeft,
  Check,
  Moon,
  Sun,
  Share2,
  Mail
} from 'lucide-react';

const firebaseConfig = {
  apiKey: "AIzaSyD8e-S7ngvhtSX-DK998-O5upF50ODNs5U",
  authDomain: "jcgc-840ae.firebaseapp.com",
  projectId: "jcgc-840ae",
  storageBucket: "jcgc-840ae.firebasestorage.app",
  messagingSenderId: "268305393490",
  appId: "1:268305393490:web:5267f97082c413d431bc8b",
  measurementId: "G-X3KC4RKGHX"
};
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

// --- Utility Functions ---
const generateFriendCode = () => {
  return Math.random().toString(36).substring(2, 8).toUpperCase();
};

const copyToClipboard = (text) => {
  const textArea = document.createElement("textarea");
  textArea.value = text;
  document.body.appendChild(textArea);
  textArea.focus();
  textArea.select();
  try {
    document.execCommand('copy');
  } catch (err) {
    console.error('Unable to copy', err);
  }
  document.body.removeChild(textArea);
};

// --- Theme Configurations ---
const themes = {
  indigo: {
    bg: 'bg-indigo-600',
    hover: 'hover:bg-indigo-700',
    text: 'text-indigo-600 dark:text-indigo-400',
    border: 'border-indigo-600',
    ring: 'focus:ring-indigo-500',
    lightBg: 'bg-indigo-50 dark:bg-indigo-950/30'
  },
  emerald: {
    bg: 'bg-emerald-600',
    hover: 'hover:bg-emerald-700',
    text: 'text-emerald-600 dark:text-emerald-400',
    border: 'border-emerald-600',
    ring: 'focus:ring-emerald-500',
    lightBg: 'bg-emerald-50 dark:bg-emerald-950/30'
  },
  rose: {
    bg: 'bg-rose-600',
    hover: 'hover:bg-rose-700',
    text: 'text-rose-600 dark:text-rose-400',
    border: 'border-rose-600',
    ring: 'focus:ring-rose-500',
    lightBg: 'bg-rose-50 dark:bg-rose-950/30'
  },
  violet: {
    bg: 'bg-violet-600',
    hover: 'hover:bg-violet-700',
    text: 'text-violet-600 dark:text-violet-400',
    border: 'border-violet-600',
    ring: 'focus:ring-violet-500',
    lightBg: 'bg-violet-50 dark:bg-violet-950/30'
  },
  amber: {
    bg: 'bg-amber-600',
    hover: 'hover:bg-amber-700',
    text: 'text-amber-600 dark:text-amber-400',
    border: 'border-amber-600',
    ring: 'focus:ring-amber-500',
    lightBg: 'bg-amber-50 dark:bg-amber-950/30'
  },
  sky: {
    bg: 'bg-sky-600',
    hover: 'hover:bg-sky-700',
    text: 'text-sky-600 dark:text-sky-400',
    border: 'border-sky-600',
    ring: 'focus:ring-sky-500',
    lightBg: 'bg-sky-50 dark:bg-sky-950/30'
  }
};

export default function App() {
  // Auth & Initialization State
  const [user, setUser] = useState(null);
  const [isInitializing, setIsInitializing] = useState(true);

  // Data State
  const [profile, setProfile] = useState(null);
  const [allUsers, setAllUsers] = useState({});
  const [chats, setChats] = useState([]);
  const [messages, setMessages] = useState([]);
  
  // UI State
  const [activeChatId, setActiveChatId] = useState(null);
  const [isEditingProfile, setIsEditingProfile] = useState(false);
  const [isSharing, setIsSharing] = useState(false);
  const [friendCodeInput, setFriendCodeInput] = useState("");
  const [messageInput, setMessageInput] = useState("");
  const [errorMsg, setErrorMsg] = useState("");
  const [copiedCode, setCopiedCode] = useState(false);
  const [copiedLink, setCopiedLink] = useState(false);
  
  // Theme State
  const [darkMode, setDarkMode] = useState(() => {
    const saved = localStorage.getItem('darkMode');
    return saved === 'true';
  });
  const [selectedColor, setSelectedColor] = useState('indigo');

  // Mobile Responsiveness
  const [showSidebar, setShowSidebar] = useState(true);

  const messagesEndRef = useRef(null);

  // Initialize Dark Mode Class
  useEffect(() => {
    localStorage.setItem('darkMode', darkMode);
  }, [darkMode]);

  // 1. Initialize Auth
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error("Authentication failed:", error);
      }
    };

    initAuth();

    const unsubscribe = onAuthStateChanged(auth, (currentUser) => {
      setUser(currentUser);
      if (!currentUser) setIsInitializing(false);
    });

    return () => unsubscribe();
  }, []);

  // 2. Fetch/Create User Profile and Listen to Public Data
  useEffect(() => {
    if (!user) return;

    // Load or create profile
    const profileRef = doc(db, 'artifacts', appId, 'public', 'data', 'users', user.uid);
    
    getDoc(profileRef).then((docSnap) => {
      if (!docSnap.exists()) {
        const newProfile = {
          uid: user.uid,
          displayName: "New User",
          pfpUrl: `https://api.dicebear.com/7.x/avataaars/svg?seed=${user.uid}`,
          friendCode: generateFriendCode(),
          themeColor: 'indigo',
          createdAt: Date.now()
        };
        setDoc(profileRef, newProfile).then(() => {
          setProfile(newProfile);
          setSelectedColor('indigo');
        });
      } else {
        const data = docSnap.data();
        setProfile(data);
        setSelectedColor(data.themeColor || 'indigo');
      }
      setIsInitializing(false);
    });

    // Listen to all users for friend discovery
    const usersQuery = collection(db, 'artifacts', appId, 'public', 'data', 'users');
    const unsubUsers = onSnapshot(usersQuery, (snapshot) => {
      const usersMap = {};
      snapshot.forEach(doc => {
        usersMap[doc.id] = doc.data();
      });
      setAllUsers(usersMap);
    }, (err) => console.error("Error fetching users:", err));

    // Listen to all chats (filter in memory)
    const chatsQuery = collection(db, 'artifacts', appId, 'public', 'data', 'chats');
    const unsubChats = onSnapshot(chatsQuery, (snapshot) => {
      const allChats = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      const myChats = allChats
        .filter(c => c.participants && c.participants.includes(user.uid))
        .sort((a, b) => (b.lastActivity || 0) - (a.lastActivity || 0));
      setChats(myChats);
    }, (err) => console.error("Error fetching chats:", err));

    return () => {
      unsubUsers();
      unsubChats();
    };
  }, [user]);

  // 3. Listen to Active Chat Messages
  useEffect(() => {
    if (!user || !activeChatId) return;

    const messagesQuery = collection(db, 'artifacts', appId, 'public', 'data', `messages_${activeChatId}`);
    const unsubMessages = onSnapshot(messagesQuery, (snapshot) => {
      const msgs = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      msgs.sort((a, b) => a.timestamp - b.timestamp);
      setMessages(msgs);
      
      setTimeout(() => {
        messagesEndRef.current?.scrollIntoView({ behavior: "smooth" });
      }, 100);
    }, (err) => console.error("Error fetching messages:", err));

    return () => unsubMessages();
  }, [activeChatId, user]);

  // --- Handlers ---

  const handleUpdateProfile = async (e) => {
    e.preventDefault();
    const formData = new FormData(e.target);
    const newName = formData.get('displayName');
    const newPfp = formData.get('pfpUrl');

    if (!newName.trim()) return;

    const profileRef = doc(db, 'artifacts', appId, 'public', 'data', 'users', user.uid);
    const updated = {
      ...profile,
      displayName: newName,
      pfpUrl: newPfp || profile.pfpUrl,
      themeColor: selectedColor
    };
    
    await setDoc(profileRef, updated, { merge: true });
    setProfile(updated);
    setIsEditingProfile(false);
  };

  const handleAddFriend = async (e) => {
    e.preventDefault();
    setErrorMsg("");
    
    const code = friendCodeInput.trim().toUpperCase();
    if (!code) return;

    if (code === profile.friendCode) {
      setErrorMsg("You can't add yourself!");
      return;
    }

    const targetUser = Object.values(allUsers).find(u => u.friendCode === code);

    if (!targetUser) {
      setErrorMsg("Friend code not found.");
      return;
    }

    const newChatId = [user.uid, targetUser.uid].sort().join('_');
    const chatRef = doc(db, 'artifacts', appId, 'public', 'data', 'chats', newChatId);
    
    const existingChat = chats.find(c => c.id === newChatId);
    if (!existingChat) {
      await setDoc(chatRef, {
        participants: [user.uid, targetUser.uid],
        lastActivity: Date.now(),
        lastMessage: "Chat created!"
      });
    }

    setFriendCodeInput("");
    setActiveChatId(newChatId);
    setShowSidebar(false);
  };

  const handleSendMessage = async (e) => {
    e.preventDefault();
    if (!messageInput.trim() || !activeChatId) return;

    const text = messageInput.trim();
    setMessageInput("");

    const newMessage = {
      senderId: user.uid,
      text: text,
      timestamp: Date.now()
    };

    const messageId = Date.now().toString() + '_' + Math.random().toString(36).substr(2, 5);
    const messageRef = doc(db, 'artifacts', appId, 'public', 'data', `messages_${activeChatId}`, messageId);
    
    await setDoc(messageRef, newMessage);

    const chatRef = doc(db, 'artifacts', appId, 'public', 'data', 'chats', activeChatId);
    await setDoc(chatRef, {
      lastActivity: Date.now(),
      lastMessage: text
    }, { merge: true });
  };

  const handleCopyCode = () => {
    copyToClipboard(profile.friendCode);
    setCopiedCode(true);
    setTimeout(() => setCopiedCode(false), 2000);
  };

  // Generate public-facing application URL
  const getAppShareUrl = () => {
    // Falls back to window.location.href or a clean relative reference
    return window.location.href;
  };

  const handleCopyShareLink = () => {
    copyToClipboard(getAppShareUrl());
    setCopiedLink(true);
    setTimeout(() => setCopiedLink(false), 2000);
  };

  const activeTheme = themes[selectedColor] || themes.indigo;

  if (isInitializing || !profile) {
    return (
      <div className="flex h-screen w-full items-center justify-center bg-slate-50 dark:bg-slate-950">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-indigo-600"></div>
      </div>
    );
  }

  let activeChatPartner = null;
  if (activeChatId) {
    const activeChatDoc = chats.find(c => c.id === activeChatId);
    if (activeChatDoc) {
      const partnerUid = activeChatDoc.participants.find(uid => uid !== user.uid);
      activeChatPartner = allUsers[partnerUid];
    }
  }

  // Generate Mailto link for Gmail sharing
  const getGmailLink = () => {
    const subject = encodeURIComponent("Chat with me on JCGC!");
    const body = encodeURIComponent(`Hey! Come chat with me directly on JCGC! Here is my unique Friend Code: #${profile.friendCode}\n\nOpen this link to chat: ${getAppShareUrl()}`);
    return `https://mail.google.com/mail/?view=cm&fs=1&su=${subject}&body=${body}`;
  };

  return (
    <div className={`${darkMode ? 'dark' : ''} h-screen w-full overflow-hidden flex`}>
      <div className="flex h-full w-full bg-slate-100 dark:bg-slate-900 overflow-hidden font-sans text-slate-800 dark:text-slate-100 transition-colors duration-200">
        
        {/* Share Modal */}
        {isSharing && (
          <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50 p-4 backdrop-blur-sm">
            <div className="bg-white dark:bg-slate-800 rounded-2xl p-6 w-full max-w-md shadow-2xl transition-all border border-slate-100 dark:border-slate-700">
              <div className="flex justify-between items-center mb-6">
                <h2 className="text-xl font-bold text-slate-800 dark:text-white flex items-center gap-2">
                  <Share2 size={22} className={activeTheme.text} /> Share App
                </h2>
                <button onClick={() => setIsSharing(false)} className="text-slate-400 hover:text-slate-600 dark:hover:text-slate-300">
                  <X size={24} />
                </button>
              </div>

              <div className="space-y-5">
                <p className="text-sm text-slate-500 dark:text-slate-400">
                  Send this link to anyone to let them join and chat with you directly. They can instantly customize their name and profile picture!
                </p>

                <div className="flex gap-2">
                  <input 
                    type="text" 
                    readOnly 
                    value={getAppShareUrl()}
                    className="flex-1 px-4 py-2.5 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-700 rounded-xl text-xs font-mono text-slate-600 dark:text-slate-300 outline-none"
                  />
                  <button 
                    onClick={handleCopyShareLink}
                    className={`${activeTheme.bg} ${activeTheme.hover} text-white px-4 py-2.5 rounded-xl font-semibold text-sm transition-all flex items-center gap-1.5 shrink-0 shadow-sm`}
                  >
                    {copiedLink ? <Check size={16} /> : <Copy size={16} />}
                    {copiedLink ? 'Copied' : 'Copy'}
                  </button>
                </div>

                <div className="border-t border-slate-100 dark:border-slate-700 pt-5">
                  <a 
                    href={getGmailLink()}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="w-full flex items-center justify-center gap-2 bg-red-600 hover:bg-red-700 text-white font-semibold py-3 rounded-xl transition-all shadow-md hover:shadow-lg"
                  >
                    <Mail size={18} />
                    Share via Gmail
                  </a>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* Profile Edit / Theme Customization Modal */}
        {isEditingProfile && (
          <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50 p-4 backdrop-blur-sm">
            <div className="bg-white dark:bg-slate-800 rounded-2xl p-6 w-full max-w-md shadow-2xl border border-slate-100 dark:border-slate-700">
              <div className="flex justify-between items-center mb-6">
                <h2 className="text-xl font-bold text-slate-800 dark:text-white">Customization & Profile</h2>
                <button onClick={() => setIsEditingProfile(false)} className="text-slate-400 hover:text-slate-600 dark:hover:text-slate-300">
                  <X size={24} />
                </button>
              </div>
              <form onSubmit={handleUpdateProfile} className="space-y-5">
                <div>
                  <label className="block text-sm font-medium text-slate-600 dark:text-slate-400 mb-1">Display Name</label>
                  <input 
                    name="displayName"
                    defaultValue={profile.displayName}
                    className="w-full px-4 py-2.5 bg-slate-50 dark:bg-slate-900 border border-slate-300 dark:border-slate-700 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none transition-all dark:text-white"
                    required
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-slate-600 dark:text-slate-400 mb-1">Profile Picture URL</label>
                  <input 
                    name="pfpUrl"
                    defaultValue={profile.pfpUrl}
                    placeholder="https://example.com/image.jpg"
                    className="w-full px-4 py-2.5 bg-slate-50 dark:bg-slate-900 border border-slate-300 dark:border-slate-700 rounded-xl focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none transition-all dark:text-white"
                  />
                  <p className="text-xs text-slate-400 dark:text-slate-500 mt-1.5">Leave blank for auto-generated avatar.</p>
                </div>

                {/* Bubble Color Picker */}
                <div>
                  <label className="block text-sm font-medium text-slate-600 dark:text-slate-400 mb-2">Message Bubble Color</label>
                  <div className="grid grid-cols-6 gap-2">
                    {Object.keys(themes).map((colorKey) => (
                      <button
                        key={colorKey}
                        type="button"
                        onClick={() => setSelectedColor(colorKey)}
                        className={`w-full h-10 rounded-xl border-2 transition-all flex items-center justify-center ${themes[colorKey].bg} ${selectedColor === colorKey ? 'border-slate-900 dark:border-white scale-105 shadow-md' : 'border-transparent opacity-80 hover:opacity-100'}`}
                        title={colorKey.toUpperCase()}
                      >
                        {selectedColor === colorKey && <Check size={18} className="text-white" />}
                      </button>
                    ))}
                  </div>
                </div>

                <button 
                  type="submit" 
                  className={`w-full ${activeTheme.bg} ${activeTheme.hover} text-white font-semibold py-3 rounded-xl transition-all shadow-md mt-6`}
                >
                  Save Changes
                </button>
              </form>
            </div>
          </div>
        )}

        {/* Sidebar */}
        <div className={`w-full md:w-80 bg-white dark:bg-slate-800 border-r border-slate-200 dark:border-slate-700 flex flex-col transition-all duration-300 ease-in-out z-10 ${showSidebar ? 'block' : 'hidden md:flex'}`}>
          
          {/* User Profile Header */}
          <div className="p-5 border-b border-slate-100 dark:border-slate-700 bg-slate-50 dark:bg-slate-900/40">
            <div className="flex items-center space-x-3 mb-4">
              <img 
                src={profile.pfpUrl} 
                alt="Profile" 
                className="w-12 h-12 rounded-full object-cover shadow-sm bg-slate-200 dark:bg-slate-700 border border-slate-300 dark:border-slate-600"
                onError={(e) => { e.target.src = `https://api.dicebear.com/7.x/initials/svg?seed=${profile.displayName}` }}
              />
              <div className="flex-1 overflow-hidden">
                <h1 className="font-bold text-lg truncate dark:text-white">{profile.displayName}</h1>
                <div className="flex items-center text-sm text-slate-500 dark:text-slate-400 mt-0.5">
                  <span className
